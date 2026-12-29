---
title: "한계를 넘어, 더 큰 메모리 공간으로"
date: 2024-02-11 12:00:00 +0900
categories: "system"
tags: ["system", "memory", "java", "javascript"]
---

64비트 프로세스로 넘어오면서 속도, 안정성, 보안 모두 크게 좋아졌습니다. 쓸 수 있는 레지스터가 늘어 데이터를 더 효율적으로 처리할 수 있게 되었고, 메모리 공간도 4GB에서 최대 18EB까지 넓어져 훨씬 많은 데이터를 다룰 수 있게 되었습니다.

대신 치러야 할 비용도 있습니다. 포인터 크기가 4바이트에서 8바이트로 두 배가 되면서, 포인터 자체가 차지하는 메모리와 캐시 공간이 크게 늘었습니다. 가상 머신처럼 Heap에 객체를 많이 만드는 환경에서는 이 포인터 크기가 메모리 사용량을 크게 좌우합니다. 그래서 많은 가상 머신이 이 문제를 풀기 위해 포인터 압축을 씁니다.

### HotSpot JVM에서의 포인터 압축

HotSpot JVM은 객체의 헤더 정보를 OOP(Ordinary Object Pointers)로 나타냅니다. OOP에는 두 가지가 들어 있습니다. 하나는 Biased Locking, Identity Hash Code, GC 등에 쓰이는 `Mark Word`이고, 다른 하나는 클래스 메타데이터를 가리키는 포인터인 `Klass`입니다. `Klass`는 Java 7 이전에는 Permanent Generation을, Java 8부터는 Metaspace를 가리킵니다.

```c++
class oopDesc {
  friend class VMStructs;
  friend class JVMCIVMStructs;
 private:
  volatile markWord _mark;
  union _metadata {
    Klass*      _klass;
    narrowKlass _compressed_klass;
  } _metadata;

  // ...
};
```

`Mark Word`의 크기는 32비트 아키텍처에서 **4바이트**, 64비트 아키텍처에서 **8바이트**입니다. 안에 담기는 데이터의 배치는 객체 상태에 따라 달라집니다.

```c++
class markWord {
 private:
  uintptr_t _value;

  // ...
};
```

**32비트 (Normal)**
```
+----------------------+-------+---------------+--------+
| identity_hashcode:25 | age:4 | biased_lock:1 | lock:2 |
+----------------------+-------+---------------+--------+
```

**64비트 (Normal)**
```
+-----------+----------------------+----------+-------+---------------+--------+
| unused:25 | identity_hashcode:31 | unused:1 | age:4 | biased_lock:1 | lock:2 |
+-----------+----------------------+----------+-------+---------------+--------+
```

- identity_hashcode: 객체의 해시값입니다. 객체가 생성될 때 System.identityHashCode(obj)가 호출되어 이 값이 정해집니다.
- age: 객체가 GC에서 얼마나 오래 살아남았는지를 나타냅니다.
- biased_lock: biased locking을 쓸 수 있는지를 나타냅니다. biased locking은 한 스레드만 자원을 두고 경쟁할 때 OS lock보다 가볍게 쓸 수 있는 잠금 방식입니다. JDK 15에서 [Deprecated](https://openjdk.org/jeps/374) 되었습니다.
- lock: 잠금 정보를 저장합니다.

Instance OOP는 객체 인스턴스를 나타내는 OOP입니다. `Mark Word`와 `Klass`를 담은 헤더, 객체 정렬을 위한 32비트 패딩, 그리고 인스턴스 필드에 대한 참조로 이루어져 있습니다.

```c++
class instanceOopDesc : public oopDesc {
 public:
  // aligned header size.
  static int header_size() { return sizeof(instanceOopDesc)/HeapWordSize; }

  // If compressed, the offset of the fields of the instance may not be aligned.
  static int base_offset_in_bytes() {
    return (UseCompressedClassPointers) ?
            klass_gap_offset_in_bytes() :
            sizeof(instanceOopDesc);

  }
};
```

64비트 아키텍처에서는 객체 참조 하나가 32비트 아키텍처보다 두 배의 공간을 차지합니다. 그만큼 메모리를 더 쓰게 되고, 쓸 수 있는 공간이 빨리 바닥나 GC(Garbage Collection)도 더 자주 일어납니다. 그래서 JVM은 객체 포인터를 압축해 메모리를 아낍니다. 32비트 참조를 쓰면서도 4GB가 넘는 Heap 공간을 쓸 수 있게 해 주는 방식입니다.

객체 참조는 32비트 패딩 뒤에 놓입니다. Heap의 시작 지점이 32비트로 정렬되어 있다면, 객체를 가리키는 포인터의 마지막 3비트는 항상 0입니다. 항상 0이니 굳이 Heap에 저장할 필요가 없습니다. 여기서 포인터가 주소 대신 오프셋을 나타내도록 바꾸면, 64비트 참조 없이도 최대 32GB(2^32+3 = 2^35 = 32GB)까지 쓸 수 있습니다. 이 최적화를 Zero-Based Compressed OOPs라고 부릅니다. JVM은 객체를 찾을 때 포인터를 왼쪽으로 3비트 시프트하고, Heap에서 포인터를 로드할 때는 오른쪽으로 3비트 시프트해 앞서 붙였던 0을 지웁니다. 이렇게 다듬은 포인터는 Heap 시작점에서부터 32비트 단위로 센 오프셋을 나타냅니다.

다만 메모리 단편화 같은 이유로 Heap의 시작점이 32비트로 정렬되지 않으면, 시프트 연산만으로는 원래 주소를 되찾을 수 없습니다. 이때는 Heap 시작 지점의 마지막 3비트를 더하는 과정이 추가로 필요해지고, 그만큼 성능이 떨어집니다.

객체 참조처럼 클래스 메타데이터를 가리키는 `Klass`도 압축할 수 있습니다. 이를 Compressed Class Pointer라고 합니다. 이렇게 하면 64비트 아키텍처에서 객체 헤더를 64비트 `Mark Word`와 32비트 `Klass`, 합쳐서 96비트로 줄일 수 있습니다.

ZGC 이전의 GC들은 Compressed OOPs를 지원했지만, ZGC는 64-bit colored pointers를 쓰기 때문에 Compressed OOPs를 쓸 수 없습니다. Compressed Class Pointer는 Compressed OOPs에 묶여 있어서 예전에는 함께 쓸 수 없었는데, Java 15부터 둘의 의존성이 분리되면서 지원되기 시작했습니다.

### V8 JavaScript 엔진에서의 포인터 압축

V8 JavaScript 엔진도 포인터 압축을 지원합니다. 다만 방식은 HotSpot JVM과 다릅니다.

V8에서는 JavaScript 값이 객체든 배열이든 숫자든 문자열이든 모두 객체로 취급되어 Heap에 할당됩니다.

그런데 JavaScript는 인덱스를 늘려 가는 반복문처럼 정수 연산을 아주 많이 합니다. 정수가 하나 늘 때마다 새 숫자 객체를 할당하면 곤란하겠죠. 그래서 V8은 포인터 태깅이라는 기법으로 Heap 포인터에 추가 데이터를 함께 저장합니다. HotSpot JVM의 객체 헤더와 비슷한 발상입니다. 태그로는 Heap 객체에 대한 강한 참조와 약한 참조를 구분할 수도 있고, 정수 값을 태그에 직접 담을 수도 있습니다. 덕분에 메모리를 더 쓰지 않고도 값을 적재할 수 있습니다.

객체는 `WORD` 단위로 정렬된 주소에 할당되므로, 최하위 2~3비트를 태깅에 쓸 수 있습니다. 32비트 아키텍처에서는 최하위 비트로 작은 정수인 Smi(Small integers)와 Heap 객체 포인터를 구별합니다. Heap 포인터라면 두 번째 최하위 비트로 강한 참조와 약한 참조를 구별합니다.

```
                        |----- 32 bits -----|
Pointer:                |_____address_____w1|
Smi:                    |___int31_value____0|
```

Smi는 부호 비트를 포함해 31비트 페이로드를 담을 수 있습니다. 포인터에는 Heap 객체 주소로 쓸 수 있는 비트가 30개 남습니다. `WORD` 정렬 때문에 할당 단위가 4바이트이므로, 주소로 가리킬 수 있는 공간은 4GB(2^30+2)입니다.

64비트 아키텍처에서는 Smi 값에 32비트를 쓸 수 있습니다.

```
            |----- 32 bits -----|----- 32 bits -----|
Pointer:    |________________address______________w1|
Smi:        |____int32_value____|00...............00|
```

포인터를 압축하려면 이 두 종류의 태그 값을 64비트 아키텍처에서 32비트 안에 맞춰 넣어야 합니다.

첫 번째 방법은 Heap을 4GB 경계에 맞춰 할당하는 것입니다. 이렇게 하면 베이스로부터의 부호 없는 32비트 오프셋만으로 포인터를 고유하게 식별할 수 있습니다.

```
+------------------+-----------------+-------+-----------------+---------------+
| V8 Instance Data | Allocated Chunk |       | Allocated Chunk |               |
+------------------+-----------------+-------+-----------------+---------------+
+------------------------------------ 4GB -------------------------------------+
Base (4GB 정렬됨)
```

Heap이 4GB 경계에 맞춰져 있으니, 모든 포인터의 상위 32비트는 같습니다.

```
            |----- 32 bits -----|----- 32 bits -----|
Pointer:    |________base_______|______offset_____w1|
```

Smi도 31비트로 제한해 하위 32비트에 두면 압축할 수 있습니다. 32비트 아키텍처의 Smi와 거의 같은 모양으로 만드는 셈입니다.

```
         |----- 32 bits -----|----- 32 bits -----|
Smi:     |sssssssssssssssssss|____int31_value___0|
```

여기서 s는 Smi 페이로드의 부호 값입니다. 부호 확장을 쓰면 1비트 산술 시프트만으로 Smi를 압축하고 해제할 수 있습니다. 이제 하위 비트만 메모리에 저장하면 되므로, 태그 값을 저장하는 데 드는 메모리가 절반으로 줄어듭니다.

압축은 간단합니다. 값을 절반으로 자르면 됩니다.

```c++
uint64_t uncompressed_tagged;
uint32_t compressed_tagged = uint32_t(uncompressed_tagged);
```

압축 해제는 조금 더 복잡합니다. Smi의 부호 확장과 포인터의 확장을 구별해야 하고, Base를 더할지 말지도 가려야 합니다.

```c++
uint32_t compressed_tagged;

uint64_t uncompressed_tagged;
if (compressed_tagged & 1) {
  // pointer case
  uncompressed_tagged = base + uint64_t(compressed_tagged);
} else {
  // Smi case
  uncompressed_tagged = int64_t(compressed_tagged);
}
```

Base를 4GB 영역의 맨 앞이 아니라 한가운데에 두는 방법도 있습니다. 그러면 압축된 값을 Base로부터의 부호 있는 32비트 오프셋으로 다룰 수 있습니다. 이 경우 Heap 전체는 더 이상 4GB 경계에 맞춰지지 않지만, Base는 여전히 정렬되어 있습니다.

```
+-----------------+--------------------+------------------+-----------------+--+
| Allocated Chunk |                    | V8 Instance Data | Allocated Chunk |  |
+-----------------+--------------------+------------------+-----------------+--+
+----------------- 2GB ----------------+----------------- 2GB -----------------+
                               Base (4GB 정렬됨)
```

이 레이아웃에서도 압축 코드는 그대로지만, 압축 해제 코드는 한결 나아집니다. 이제 부호 확장은 Smi와 포인터가 같이 쓰고, 남는 분기는 포인터에 Base를 더할지 여부 하나뿐입니다.

```c++
int32_t compressed_tagged;

// Common code for both pointer and Smi cases
int64_t uncompressed_tagged = int64_t(compressed_tagged);
if (uncompressed_tagged & 1) {
  // pointer case
  uncompressed_tagged += base;
}
```

여기서 한 걸음 더 나아가, Smi의 상위 32비트는 무시하고 쓰지 않는다고 정하면 분기를 아예 없앨 수 있습니다. 이 방식을 "Smi-corrupting"이라고 부릅니다. 이렇게 하면 첫 번째 Heap 레이아웃으로 다시 돌아갈 수 있습니다.

```
         |----- 32 bits -----|----- 32 bits -----|
Pointer: |________base_______|______offset_____w1|
Smi:     |......garbage......|____int31_value___0|
```

```c++
// New decompression implementation
int64_t uncompressed_tagged = base + int64_t(compressed_tagged);
```

V8은 이런 포인터 압축으로 Heap 크기를 최대 43%까지 줄였고, CPU도 덜 쓰고 GC 시간도 줄였습니다.

HotSpot JVM과 달리 Heap 크기는 여전히 4GB로 묶여 있지만, 헤더에 쓰는 메모리는 더 적습니다. Chrome의 V8은 원래 64비트 아키텍처에서도 Heap 크기가 최대 4GB로 제한되어 있어서, 포인터 압축을 항상 쓸 수 있고 최대 메모리 크기도 달라지지 않습니다. 하지만 Node.js처럼 V8을 쓰는 다른 런타임에서는 Heap이 4GB를 넘으면 포인터 압축을 쓸 수 없습니다.

### 32비트의 크기와 64비트 성능, x32 ABI

리눅스 커널은 이런 32비트 포인터를 직접 지원합니다. x32 ABI는 Linux 커널이 쓰는 ABI(Application Binary Interface) 가운데 하나로, Intel과 AMD의 64비트 하드웨어에서 정수, long, 포인터를 모두 32비트로 다룹니다. 이를 ILP32(Integers, Longs, and Pointers are 32 bits)라고 합니다.

x32 ABI를 쓰면 x86-64 아키텍처의 장점은 그대로 누리면서 64비트 포인터의 오버헤드만 덜어낼 수 있습니다. 넉넉한 CPU 레지스터, 뛰어난 부동 소수점 성능, 빠른 위치 독립적 코드, 공유 라이브러리, 레지스터를 통한 함수 매개변수 전달, 빠른 syscall 명령어를 모두 그대로 쓸 수 있습니다. 가상 주소 공간은 4GB로 제한되지만, 포인터가 작아진 만큼 캐시에 더 많은 코드와 데이터를 올릴 수 있어 실행 속도가 빨라집니다.

테스트 결과를 보면 x32 ABI는 181.mcf SPEC CPU 2000 벤치마크에서 x86-64보다 40% 빨랐고, SPEC CPU 정수 벤치마크에서도 5~8% 더 빨랐습니다. 다만 부동 소수점 벤치마크에서는 x86-64보다 나을 게 없는 경우도 있었습니다.

[HotSpot](https://bugs.openjdk.org/browse/JDK-8046561)과 [V8](https://groups.google.com/g/v8-users/c/c-_URSZqTq8?pli=1)에도 x32 지원이 제안된 적이 있습니다. 하지만 바꿔야 할 부분이 너무 많아 아직까지 반영되지 않았습니다.

## 참고 자료

- [Java 객체는 어떻게 이루어져 있을까](https://velog.io/@dev_dong07/Java-객체는-어떻게-이루어져-있을까)
- [Compressed OOPs in the JVM](https://www.baeldung.com/jvm-compressed-oops)
- [Java Objects Inside Out](https://shipilev.net/jvm/objects-inside-out)
- [ObjectHeader32.txt](https://gist.github.com/arturmkrtchyan/43d6135e8a15798cc46c)
- [OpenJDK](https://github.com/openjdk/jdk)
- [Java Biased Lock](https://taes-k.github.io/2021/08/29/java-biased-lock/)
- [Pointer Compression](https://v8.dev/blog/pointer-compression)
- [x32 ABI](https://en.wikipedia.org/wiki/x32_ABI)
