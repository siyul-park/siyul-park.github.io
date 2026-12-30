---
title: "Go에서 타입 정보는 어디에 저장될까?"
date: 2024-03-27 00:00:00 +0900
categories: "system"
tags: ["system", "memory", "golang"]
---

리플렉션을 쓰면 런타임에 객체의 타입 정보를 읽어 객체를 유연하게 다룰 수 있습니다. 그러려면 런타임이 객체의 메타 정보에 접근할 수 있어야 합니다. 그렇다면 Go는 이 타입 정보를 어디에 저장할까요?

`reflect` 패키지의 `TypeOf` 함수는 매개변수로 받은 인터페이스 값 `i`의 주소를 `unsafe.Pointer`로 바꾼 뒤, 인터페이스 값의 헤더를 나타내는 `*emptyInterface`로 형변환합니다. `emptyInterface`에는 객체의 타입을 나타내는 `abi.Type`의 주소와 객체의 시작 주소를 나타내는 `unsafe.Pointer`가 들어 있습니다.

이렇게 변환하려면 `unsafe.Pointer`가 가리키는 값과 `emptyInterface`의 메모리 레이아웃이 같아야 합니다. `unsafe.Pointer` 자체는 주소 하나만 담으며 타입 정보를 가지고 있지 않습니다. 타입의 주소와 객체의 주소를 함께 가지고 있는 것은 이 포인터가 가리키는 인터페이스 값입니다.

```go
// emptyInterface is the header for an interface{} value.
type emptyInterface struct {
	typ  *abi.Type
	word unsafe.Pointer
}

// TypeOf returns the reflection [Type] that represents the dynamic type of i.
// If i is a nil interface value, TypeOf returns nil.
func TypeOf(i any) Type {
	eface := *(*emptyInterface)(unsafe.Pointer(&i))
	// Noescape so this doesn't make i to escape. See the comment
	// at Value.typ for why this is safe.
	return toType((*abi.Type)(noescape(unsafe.Pointer(eface.typ))))
}
```

`unsafe.Pointer`는 이 인터페이스 값을 `emptyInterface`로 읽을 수 있게 해 줄 뿐입니다. `unsafe` 패키지의 문서도 `Pointer`를 임의의 타입을 가리키는 포인터라고 설명합니다.

```go
// Pointer represents a pointer to an arbitrary type. There are four special operations
// available for type Pointer that are not available for other types:
//   - A pointer value of any type can be converted to a Pointer.
//   - A Pointer can be converted to a pointer value of any type.
//   - A uintptr can be converted to a Pointer.
//   - A Pointer can be converted to a uintptr.
// ...
type Pointer *ArbitraryType
```

인터페이스 값에 담긴 타입의 주소는 값을 `any`로 변환할 때 들어갑니다. 컴파일러는 변환할 값의 타입을 이미 알고 있으므로, 값을 가리키는 주소와 함께 `abi.Type`의 주소를 넣어 둡니다. 덕분에 런타임에 객체의 타입 정보에 접근할 수 있습니다.

Go는 타입을 `abi.Type` 구조체로 표현합니다. 이 구조체에는 객체의 크기, 포인터를 담을 수 있는 바이트 수, 해시 값, 추가 타입 정보를 나타내는 플래그 같은 값이 저장됩니다.

```go
// Type is the runtime representation of a Go type.
//
// Be careful about accessing this type at build time, as the version
// of this type in the compiler/linker may not have the same layout
// as the version in the target binary, due to pointer width
// differences and any experiments. Use cmd/compile/internal/rttype
// or the functions in compiletype.go to access this type instead.
// (TODO: this admonition applies to every type in this package.
// Put it in some shared location?)
type Type struct {
	Size_       uintptr
	PtrBytes    uintptr // number of (prefix) bytes in the type that can contain pointers
	Hash        uint32  // hash of type; avoids computation in hash tables
	TFlag       TFlag   // extra type information flags
	Align_      uint8   // alignment of variable with this type
	FieldAlign_ uint8   // alignment of struct field with this type
	Kind_       uint8   // enumeration for C
	// function for comparing objects of this type
	// (ptr to object A, ptr to object B) -> ==?
	Equal func(unsafe.Pointer, unsafe.Pointer) bool
	// GCData stores the GC type data for the garbage collector.
	// If the KindGCProg bit is set in kind, GCData is a GC program.
	// Otherwise it is a ptrmask bitmap. See mbitmap.go for details.
	GCData    *byte
	Str       NameOff // string form
	PtrToThis TypeOff // type for pointer to this type, may be zero
}
```

컴파일러가 만든 `abi.Type`은 실행 파일의 읽기 전용 영역에 저장되고, 같은 타입의 값을 담은 `any` 값은 모두 같은 `abi.Type`을 가리킵니다.

그런데 인터페이스 값이 없어도, 포인터를 가진 객체가 힙에 할당되면 타입에서 얻은 메타 정보가 따로 저장됩니다. 가비지 컬렉터는 객체의 주소로 이 정보를 찾아 객체 안의 어디에 포인터가 있는지 알아냅니다.

이 메타 정보가 저장되는 위치는 객체의 크기에 따라 달라집니다. 작은 객체는 객체가 속한 `mspan`이 관리하는 메모리 끝의 비트맵에 어느 워드가 포인터인지만 기록하고, 중간 크기 객체는 객체의 값 바로 앞에 `abi.Type`의 주소를 저장합니다. 큰 객체는 객체마다 독립적인 `mspan`을 쓰기 때문에, `abi.Type`의 주소도 각자의 `mspan`에 저장됩니다. 포인터가 없는 객체에는 이런 정보를 남기지 않습니다.

```go
func mallocgc(size uintptr, typ *_type, needzero bool) unsafe.Pointer {
	// ...

	// Determine if it's a 'small' object that goes into a size-classed span.
	//
	// Note: This comparison looks a little strange, but it exists to smooth out
	// the crossover between the largest size class and large objects that have
	// their own spans. The small window of object sizes between maxSmallSize-mallocHeaderSize
	// and maxSmallSize will be considered large, even though they might fit in
	// a size class. In practice this is completely fine, since the largest small
	// size class has a single object in it already, precisely to make the transition
	// to large objects smooth.
	if size <= maxSmallSize-mallocHeaderSize {
		if noscan && size < maxTinySize {
			// ...

			// Allocate a new maxTinySize block.
			span = c.alloc[tinySpanClass]
			v := nextFreeFast(span)
			if v == 0 {
				v, span, shouldhelpgc = c.nextFree(tinySpanClass)
			}
			x = unsafe.Pointer(v)
			(*[2]uint64)(x)[0] = 0
			(*[2]uint64)(x)[1] = 0
			// See if we need to replace the existing tiny block with the new one
			// based on amount of remaining free space.
			if !raceenabled && (size < c.tinyoffset || c.tiny == 0) {
				// Note: disabled when race detector is on, see comment near end of this function.
				c.tiny = uintptr(x)
				c.tinyoffset = size
			}
			size = maxTinySize
		} else {
			hasHeader := !noscan && !heapBitsInSpan(size)
			if goexperiment.AllocHeaders && hasHeader {
				size += mallocHeaderSize
			}
			var sizeclass uint8
			if size <= smallSizeMax-8 {
				sizeclass = size_to_class8[divRoundUp(size, smallSizeDiv)]
			} else {
				sizeclass = size_to_class128[divRoundUp(size-smallSizeMax, largeSizeDiv)]
			}
			size = uintptr(class_to_size[sizeclass])
			spc := makeSpanClass(sizeclass, noscan)
			span = c.alloc[spc]
			v := nextFreeFast(span)
			if v == 0 {
				v, span, shouldhelpgc = c.nextFree(spc)
			}
			x = unsafe.Pointer(v)
			if needzero && span.needzero != 0 {
				memclrNoHeapPointers(x, size)
			}
			if goexperiment.AllocHeaders && hasHeader {
				header = (**_type)(x)
				x = add(x, mallocHeaderSize)
				size -= mallocHeaderSize
			}
		}
	} else {
		shouldhelpgc = true
		// For large allocations, keep track of zeroed state so that
		// bulk zeroing can be happen later in a preemptible context.
		span = c.allocLarge(size, noscan)
		span.freeindex = 1
		span.allocCount = 1
		size = span.elemsize
		x = unsafe.Pointer(span.base())
		if needzero && span.needzero != 0 {
			if noscan {
				delayedZeroing = true
			} else {
				memclrNoHeapPointers(x, size)
			}
		}
		if goexperiment.AllocHeaders && !noscan {
			header = &span.largeType
		}
	}
	if !noscan {
		if goexperiment.AllocHeaders {
			c.scanAlloc += heapSetType(uintptr(x), dataSize, typ, header, span)
		} else {
			var scanSize uintptr
			heapBitsSetType(uintptr(x), size, dataSize, typ)
			if dataSize > typ.Size_ {
				// Array allocation. If there are any
				// pointers, GC has to scan to the last
				// element.
				if typ.Pointers() {
					scanSize = dataSize - typ.Size_ + typ.PtrBytes
				}
			} else {
				scanSize = typ.PtrBytes
			}
			c.scanAlloc += scanSize
		}
	}

	// ...

	return x
}
```

```go
// heapSetType records that the new allocation [x, x+size)
// holds in [x, x+dataSize) one or more values of type typ.
// (The number of values is given by dataSize / typ.Size.)
// If dataSize < size, the fragment [x+dataSize, x+size) is
// recorded as non-pointer data.
// It is known that the type has pointers somewhere;
// malloc does not call heapSetType when there are no pointers.
//
// There can be read-write races between heapSetType and things
// that read the heap metadata like scanobject. However, since
// heapSetType is only used for objects that have not yet been
// made reachable, readers will ignore bits being modified by this
// function. This does mean this function cannot transiently modify
// shared memory that belongs to neighboring objects. Also, on weakly-ordered
// machines, callers must execute a store/store (publication) barrier
// between calling this function and making the object reachable.
func heapSetType(x, dataSize uintptr, typ *_type, header **_type, span *mspan) (scanSize uintptr) {
	const doubleCheck = false

	gctyp := typ
	if header == nil {
		if doubleCheck && (!heapBitsInSpan(dataSize) || !heapBitsInSpan(span.elemsize)) {
			throw("tried to write heap bits, but no heap bits in span")
		}
		// Handle the case where we have no malloc header.
		scanSize = span.writeHeapBitsSmall(x, dataSize, typ)
	} else {
		// ...

		// Write out the header.
		*header = gctyp
		scanSize = span.elemsize
	}
    
    // ...
	return
}
```

가비지 컬렉터가 쓰는 이 메타 정보도 `unsafe.Pointer` 안이 아니라 힙 쪽에 저장되고, `reflect.TypeOf`는 이 정보를 읽지 않습니다. 리플렉션이 읽는 타입 정보는 인터페이스 값에 담긴 주소가 가리키는 `abi.Type`에 있으며, 컴파일러가 만든 `abi.Type`은 실행 파일의 읽기 전용 영역에 저장됩니다.

## 참고 자료
- [Go](https://github.com/golang/go)
