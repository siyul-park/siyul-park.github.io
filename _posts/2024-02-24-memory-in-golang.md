---
title: "함께 보는 Go 메모리"
date: 2024-02-24 12:00:00 +0900
categories: "system"
tags: ["system", "memory", "golang"]
---

Go는 정적 타입 컴파일 언어의 효율은 그대로 두면서, 동적 언어처럼 편하게 쓸 수 있도록 설계된 언어입니다.

컴파일이 빠르고, 덕 타이핑(Duck Typing)과 런타임 리플렉션(Reflection)을 지원해서 동적 언어를 쓰는 것과 비슷한 느낌을 줍니다. 예약어가 적고 간결하고 단순한 언어를 지향하기 때문에, 코드를 이해하고 관리하는 데 드는 비용도 적습니다. 동시성(Concurrency)도 잘 다룹니다. 고루틴(Goroutine)은 아주 작은 스택(2KB)과 프로그램 카운터(PC), 스택 포인터(SP)만 차지하는 경량 스레드이고, 고루틴끼리는 채널(Channel)로 데이터를 쉽게 주고받을 수 있습니다.

그러려면 고루틴 수천 개가 동시에 돌아가도 메모리가 안전하고 효율적으로 관리되어야 했습니다. 그래서 Go는 비싼 원자적 연산이 필요한 레퍼런스 카운팅(Reference Counting) 대신 CMS(Concurrent Mark Sweep) 방식의 GC(Garbage Collection)를 씁니다. 게다가 Go는 가상 머신 위에서 도는 언어가 아니어서, 런타임 기능이 모두 실행 파일 안에 들어갑니다. 그래서 GC를 비롯한 런타임 기능은 오버헤드를 줄이기 위해 최대한 간결하게 작성되어야 했습니다.

## 메모리 구조

초창기 GC의 성능은 끔찍했습니다. 늘 전체 CPU 자원의 25%를 쓰면서도 STW가 자주 일어나 런타임이 멈추곤 했습니다. Read Barrier Free Concurrent Copying GC로 개선하려는 시도도 있었습니다. 하지만 C로 짜인 런타임을 Go로 다시 쓰고 컴파일러 성능을 끌어올리는 일이 먼저였기 때문에, 결국 GC를 병렬로 실행할 수 있게 바꾸는 데서 그쳤습니다.

그 뒤로는 압축 대신 TCMalloc을 바탕으로 한 자체 메모리 관리 방식이 들어왔습니다.

### mspan

이 방식은 메모리를 67가지 크기의 페이지 블록으로 나눕니다. 그리고 같은 크기의 페이지 블록을 묶어 `mspan`을 만듭니다. `mspan`은 페이지의 시작 주소, 크기, 포함된 페이지 수, sweep 상태를 가진 이중 연결 리스트입니다. 같은 페이지 크기에 대해 `mspan`은 두 종류가 있습니다. 포인터를 가진 객체를 담는 `scan`, 그리고 포인터가 없어서 객체의 의존성을 더 따라가지 않아도 되는 `nonscan`입니다.

```go
type mspan struct {
	// ...
	
	next *mspan 
	prev *mspan 
	
	startAddr uintptr
	npages    uintptr

	allocBits  *gcBits
	gcmarkBits *gcBits
	pinnerBits *gcBits

	sweepgen  uint32
	spanclass spanClass     
	
	// ...
}
```

객체의 메타 정보는 헤더에 두지 않고 `mspan` 안의 비트로 관리합니다. `allocBits`는 할당 여부를, `gcmarkBits`는 GC 과정에서 쓰는 정보를, `pinnerBits`는 객체가 고정되었는지를 나타냅니다. GC가 정리를 할 때는 이전 `gcmarkBits`를 초기화하고, `allocBits`를 `gcmarkBits`로 바꿉니다.

### mcache

각 고루틴이 잠금 없이 빠르게 메모리를 할당할 수 있도록, 로컬 스레드 캐시인 `mcache`가 있습니다.

```go
type mcache struct {
	// ...

	tiny       uintptr
	alloc      [numSpanClasses]*mspan 
	stackcache [_NumStackOrders]stackfreelist
	
	// ...
}
```

`mcache`에는 세 가지가 있습니다. 크기와 수명이 정해진 객체를 담는 `stackcache`, 16B보다 작은 객체를 담는 `tiny`, 32KB보다 작은 값을 담는 `alloc`입니다. 쓸 수 있는 `mspan`이 없으면 `mcentral`에 요청해 새 `mspan`을 받아 옵니다.

### mcentral

페이지 크기가 같은 `mspan`은 모두 `mcentral`로 묶입니다. `mcentral`에는 빈 페이지가 남아 있어 할당할 수 있는 `partial`과, 더는 할당할 수 없는 `full`이 있습니다.

```go
type mcentral struct {
	// ...

	spanclass spanClass
	partial  [2]spanSet
	full     [2]spanSet
	
	// ...
}
```

`partial`과 `full`은 각각 정리되지 않은 `mspan` 묶음과 정리된 `mspan` 묶음으로 이루어져 있고, 이 두 묶음은 주기적으로 역할을 바꿉니다. 메모리가 아직 쓰이고 있으면 정리되지 않은 쪽에서 꺼내 정리된 쪽에 넣습니다. 메모리 할당은 정리된 쪽에서 일어납니다.

### mheap

모든 종류의 `mcentral`이 모여 힙을 이룹니다. `spanClass`마다 `mcentral`이 따로 있기 때문에, `spanClass`가 다른 할당 요청은 잠금 없이 동시에 처리할 수 있습니다.

```go
type mheap struct {
	//...

	sweepgen  uint32 
	allspans  []*mspan 
	allArenas []arenaIdx
	central   [numSpanClasses]struct {
		mcentral mcentral
		pad      [(cpu.CacheLinePadSize - unsafe.Sizeof(mcentral{})%cpu.CacheLinePadSize) % cpu.CacheLinePadSize]byte
	}
	
	// ...
}
```

할당할 메모리가 바닥나면 `mheap`은 운영체제에서 `arena`라는 큰 메모리 페이지를 받아 와 `mspan`을 만들고 `mcentral`을 늘립니다.

## 메모리 할당

Go는 객체를 크기별로 나누고, 크기마다 다른 정책으로 메모리를 할당합니다.

### Tiny

작은 문자열처럼 16바이트보다 작은 객체는 "Tiny allocator"가 맡습니다. 여러 요청을 16바이트짜리 메모리 블록 하나로 묶어 `mcache`에 할당합니다. 블록을 쉽게 해제하고 낭비를 줄이려면, 이런 객체는 포인터를 가지고 있으면 안 됩니다. `mcache`에 쓸 수 있는 `mspan`이 없으면 `mheap`에 있는 `mcentral`에서 새 `mspan`을 받아 옵니다. `mcentral`도 마찬가지로, 쓸 수 있는 `mspan`이 없으면 OS에서 새 `arena`를 받아 `mspan`을 만들어 돌려줍니다.

### Small

16바이트보다 크고 32킬로바이트보다 작은 보통 객체도 Tiny처럼 `mcache`에 할당됩니다. 다만 메모리 블록 하나로 묶는 과정은 없고, 객체가 포인터를 가지고 있어서 GC 과정에서 재귀적으로 스캔될 수 있습니다. 요청한 객체 크기와 가장 가까운 `mspan` 종류를 찾아 `mcache`에 할당합니다. `mcache`에 쓸 수 있는 `mspan`이 없으면 `mheap`에 있는 `mcentral`에서 새 `mspan`을 받아 옵니다. `mcentral`도 마찬가지로, 쓸 수 있는 `mspan`이 없으면 OS에서 새 `arena`를 받아 `mspan`을 만들어 돌려줍니다.

### Large

32킬로바이트보다 큰 객체는 여러 고루틴이 함께 쓸 가능성이 높습니다. 그래서 할당과 접근에 드는 오버헤드를 줄이려고 `mcache`를 거치지 않고 `mheap`에 바로 할당합니다. 요청한 객체 크기와 가장 가까운 `mspan` 종류를 찾아 `mcentral`에서 새 `mspan`을 받아 옵니다. 쓸 수 있는 `mspan`이 없으면 OS에서 새 `arena`를 받아 `mspan`을 만들어 돌려줍니다.

## Garbage Collector (GC)

Go의 GC는 쓰기 장벽을 쓰고, 여러 스레드가 병렬로 마킹과 정리를 합니다. JVM의 CMS GC와 달리 세대별 GC나 압축은 지원하지 않습니다.

Go의 GC는 Request Oriented Collector(ROC)를 바탕으로 합니다. 컴파일 단계에서 수명이 정해진 객체는 최대한 스택에 할당하고, 끝났거나 휴면 중인 고루틴과 관련된 자원은 더 빨리 해제할 수 있다고 가정하는 방식입니다. 덕분에 전역 동기화를 최대한 줄이고 쉽게 확장할 수 있게 만들어졌습니다. 여기에 TCMalloc에서 영감을 받은 고루틴별 캐시와 크기별 할당으로 단편화도 줄였습니다.

초기 구현에서는 쓰기 장벽을 항상 켜 둬야 했기 때문에, 비복사 세대별 GC를 구현하려는 시도가 있었습니다. 하지만 개선한 쓰기 장벽도 충분히 빠르지 않았습니다. 게다가 똑똑한 컴파일러 덕분에 수명이 짧은 객체가 이미 많이 스택에 할당되고 있어서, 다른 런타임 언어의 세대별 GC만큼 효과가 나지 않았습니다. 결국 Go는 세대별 GC 없이 쓰기 장벽을 최소화하는 쪽으로 방향을 잡았습니다.

### GC 준비

먼저 GC를 실행해도 안전한 지점에 도달하기 위해 모든 고루틴을 멈춥니다. 그다음 마킹은 되었지만 아직 정리되지 않은 `mspan`을 정리합니다.

### 객체 마킹

`gcphase`를 `_GCoff`에서 `_GCmark`로 바꿔 마킹 단계를 준비합니다. 이때 모든 고루틴의 쓰기 장벽을 켜고 루트 마킹 작업을 준비하는데, 쓰기 장벽을 켜는 동안 Stop-the-World(STW)가 일어납니다. 이어서 고루틴의 스택을 병렬로 스캔해 관련 객체를 회색으로 표시합니다. 스캔하는 동안 해당 고루틴은 잠시 멈춥니다. 모든 고루틴의 스캔이 끝나면 찾은 회색 객체가 아직 살아 있는지 확인하고, 살아 있으면 검은색으로 표시합니다. 회색 객체를 스캔하는 동안에도 STW가 일어납니다.

그다음 다시 STW를 걸고 `gcphase`를 `_GCmarktermination`으로 바꿉니다. 마킹 단계에서 쓴 워커를 정리하고, Pacer가 다음 GC 주기를 계산합니다. Pacer는 힙 크기가 살아남은 힙 크기의 2배에 이르면 다음 GC를 실행합니다. 이 비율은 `GOGC`로 조정할 수 있습니다.

### 객체 정리

정리를 준비하려고 `gcphase`를 `_GCoff`로 바꾸고 쓰기 장벽을 끕니다. 그런 다음 STW를 풀고, 검은색이 되지 못한 흰색 객체를 정리합니다. 이 과정은 고루틴을 멈추지 않고 `mspan`을 병렬로 정리합니다.

## 참고 자료
- [Go](https://github.com/golang/go)
- [Getting to Go: The Journey of Go's Garbage Collector](https://go.dev/blog/ismmkeynote)
- [A Guide to the Go Garbage Collector](https://tip.golang.org/doc/gc-guide)
- [A visual guide to Go Memory Allocator from scratch (Golang)](https://medium.com/%2540ankur_anand/a-visual-guide-to-golang-memory-allocator-from-ground-up-e132258453ed)
- [Request Oriented Collector (ROC) Algorithm](http://golang.org/s/gctoc)
- [Go/Golang Memory Management](https://syntaxsugar.tistory.com/entry/Golang-Memory-Management)
