---
title: "함께 보는 Go 메모리"
date: 2024-02-24 12:00:00 +0900
categories: "system"
tags: ["system", "memory", "golang"]
---

Go는 정적 타입 컴파일 언어의 효율을 유지하면서도 동적 언어처럼 편하게 쓸 수 있도록 설계된 언어입니다.

컴파일이 빠르고, 덕 타이핑과 런타임 리플렉션을 지원해서 동적 언어를 쓰는 것과 비슷한 느낌을 줍니다. 예약어가 적고, 간결하고 단순한 언어를 지향하기 때문에 코드를 이해하고 관리하는 데 드는 비용도 적습니다. 동시성도 잘 다룹니다. 고루틴은 2KB의 아주 작은 스택과 프로그램 카운터, 스택 포인터만 가지는 경량 스레드이고, 고루틴끼리는 채널로 데이터를 쉽게 주고받을 수 있습니다.

이렇게 동시성을 지원하려면 고루틴 수천 개가 동시에 돌아가도 메모리를 안전하고 효율적으로 관리할 수 있어야 했습니다. 그래서 Go는 비싼 원자적 연산이 필요한 레퍼런스 카운팅 대신 CMS(Concurrent Mark Sweep) 방식의 GC(Garbage Collection)를 씁니다. 또 Go는 가상 머신 위에서 도는 언어가 아니어서 런타임 기능이 모두 실행 파일 안에 들어갑니다. 그래서 오버헤드를 줄이려면 GC를 비롯한 런타임 기능을 최대한 간결하게 구현해야 했습니다.

## 메모리 구조

Go는 압축 대신 TCMalloc을 바탕으로 한 자체 메모리 관리 방식을 씁니다.

### mspan

이 방식은 작은 객체를 크기에 따라 67가지 등급으로 나누고, 연속된 페이지를 묶어 같은 등급의 객체만 담는 `mspan`을 만듭니다. `mspan`은 페이지의 시작 주소, 크기, 포함된 페이지 수, 정리(sweep) 상태를 가지며, 이중 연결 리스트로 서로 이어집니다. 크기 등급이 같은 `mspan`도 두 종류로 나뉩니다. `scan`은 포인터를 가진 객체를 담고, `nonscan`은 포인터가 없어서 의존성을 더 따라가지 않아도 되는 객체를 담습니다.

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

객체의 할당과 마킹 상태는 객체의 헤더에 두지 않고 `mspan`의 비트로 관리합니다. `allocBits`는 할당 여부를, `gcmarkBits`는 GC 과정에서 쓰는 정보를, `pinnerBits`는 객체가 고정되었는지를 나타냅니다. GC가 객체를 정리할 때는 `gcmarkBits`를 새 `allocBits`로 삼고, `gcmarkBits`는 빈 비트로 새로 만듭니다.

### mcache

`mcache`는 고루틴이 잠금 없이 빠르게 메모리를 할당할 수 있도록 둔 캐시입니다. 스레드 로컬 캐시와 비슷하지만, 고루틴을 실행하는 논리 프로세서인 P마다 하나씩 있습니다.

```go
type mcache struct {
	// ...

	tiny       uintptr
	alloc      [numSpanClasses]*mspan 
	stackcache [_NumStackOrders]stackfreelist
	
	// ...
}
```

`mcache`는 메모리를 세 곳에 나눠 관리합니다. 고루틴의 스택으로 쓸 메모리는 `stackcache`에 두고, 16바이트보다 작고 포인터가 없는 객체는 `tiny`에, 32KB보다 작은 나머지 객체는 `alloc`에 담습니다. `alloc`에 쓸 수 있는 `mspan`이 없으면 `mcentral`에 요청해 새 `mspan`을 받아 옵니다.

### mcentral

`spanClass`가 같은 `mspan`은 모두 `mcentral`로 묶입니다. `mcentral`에는 객체를 담을 자리가 남아 있어 할당할 수 있는 `partial`과, 더는 할당할 수 없는 `full`이 있습니다.

```go
type mcentral struct {
	// ...

	spanclass spanClass
	partial  [2]spanSet
	full     [2]spanSet
	
	// ...
}
```

`partial`과 `full`은 각각 정리되지 않은 `mspan` 묶음과 정리된 `mspan` 묶음으로 이루어져 있고, 이 두 묶음은 주기적으로 역할을 바꿉니다. 메모리가 아직 쓰이고 있는 `mspan`은 정리되지 않은 묶음에서 꺼내 정리된 묶음에 넣습니다. 메모리 할당은 정리된 묶음에서 일어납니다.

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

작은 문자열처럼 16바이트보다 작은 객체는 Tiny allocator가 처리합니다. 여러 요청을 16바이트짜리 메모리 블록 하나로 묶어 `mcache`에 할당합니다. 블록을 쉽게 해제하고 낭비를 줄이려면 이런 객체는 포인터를 가지고 있으면 안 됩니다. `mcache`에 쓸 수 있는 `mspan`이 없으면 `mheap`에 있는 `mcentral`에서 새 `mspan`을 받아 옵니다. `mcentral`도 마찬가지로, 쓸 수 있는 `mspan`이 없으면 운영체제에서 새 `arena`를 받아 `mspan`을 만들어 돌려줍니다.

### Small

16바이트보다 크고 32KB보다 작은 보통 객체도 Tiny처럼 `mcache`에 할당합니다. 다만 여러 요청을 메모리 블록 하나로 묶지는 않습니다. 또 Tiny와 달리 포인터를 가진 객체도 할당할 수 있고, 이런 객체는 GC가 재귀적으로 스캔합니다. 할당할 때는 요청한 객체 크기와 가장 가까운 `mspan` 종류를 찾습니다. `mcache`에 쓸 수 있는 `mspan`이 없을 때 `mcentral`이나 운영체제에서 받아 오는 과정은 Tiny와 같습니다.

### Large

32KB보다 큰 객체는 크기 등급으로 나누지 않고, `mcache`와 `mcentral`을 거치지 않고 `mheap`에 바로 할당합니다. `mheap`은 요청한 크기를 담는 데 필요한 만큼 페이지를 모아 그 객체만 쓰는 `mspan`을 만들어 돌려줍니다. 남은 페이지가 모자라면 운영체제에서 새 `arena`를 받아 옵니다.

## Garbage Collector (GC)

초창기 GC의 성능은 끔찍했습니다. STW(Stop-the-World)가 자주 일어나 런타임이 멈추곤 했습니다. Read Barrier Free Concurrent Copying GC로 개선하려는 시도도 있었습니다. 하지만 C로 작성된 런타임을 Go로 다시 쓰고 컴파일러 성능을 높이는 일이 먼저였기 때문에, 결국 GC를 애플리케이션과 동시에 실행할 수 있게 바꾸는 데 그쳤습니다. 이렇게 바뀐 GC는 마킹하는 동안 전체 CPU 자원의 25%를 씁니다.

Request Oriented Collector라는 방식을 시도한 적도 있습니다. 끝났거나 휴면 중인 고루틴과 관련된 자원은 더 빨리 해제할 수 있다고 가정하는 방식입니다. 전역 동기화를 최대한 줄이고 쉽게 확장할 수 있을 것으로 기대했지만, 쓰기 장벽을 항상 켜 둬야 해서 컴파일러를 비롯한 여러 프로그램이 크게 느려졌고 결국 채택되지 않았습니다.

그다음에는 비복사 세대별 GC를 구현하려는 시도가 있었습니다. 하지만 이 방식도 쓰기 장벽을 항상 켜 둬야 했고, 개선한 쓰기 장벽도 충분히 빠르지 않았습니다. 게다가 똑똑한 컴파일러 덕분에 수명이 짧은 객체가 이미 스택에 많이 할당되고 있어서, 런타임이 있는 다른 언어의 세대별 GC만큼 효과가 나지 않았습니다. 결국 Go는 세대별 GC 없이 쓰기 장벽을 최소화하는 쪽으로 방향을 잡았습니다.

이렇게 자리 잡은 Go의 GC는 쓰기 장벽을 사용하고, 여러 스레드로 마킹과 정리를 병렬로 처리합니다. 세대를 나누는 JVM의 CMS GC와 달리 세대별 GC는 지원하지 않습니다. 압축도 하지 않습니다.

Go는 컴파일 단계의 이스케이프 분석으로 수명이 정해진 객체를 최대한 스택에 할당해, GC가 처리할 객체를 줄입니다. 여기에 TCMalloc에서 영감을 받은 P별 캐시와 크기별 할당으로 단편화도 줄였습니다.

GC는 준비, 마킹, 정리 순서로 진행됩니다.

### GC 준비

먼저 GC를 실행해도 안전한 지점에 도달하기 위해 모든 고루틴을 멈춥니다. 그다음 마킹은 끝났지만 아직 정리되지 않은 `mspan`을 정리합니다.

### 객체 마킹

`gcphase`를 `_GCoff`에서 `_GCmark`로 바꿔 마킹 단계를 준비합니다. 이때 모든 고루틴의 쓰기 장벽을 켜고 루트 마킹 작업을 준비하는데, 쓰기 장벽을 켜는 동안 STW가 일어납니다. 이어서 고루틴의 스택을 병렬로 스캔해 관련 객체를 회색으로 표시합니다. 스캔하는 동안 해당 고루틴은 잠시 멈춥니다. 그다음 회색 객체를 하나씩 스캔해 검은색으로 표시하고, 그 객체가 가리키는 다른 객체를 회색으로 표시합니다. 회색 객체를 스캔하는 작업은 애플리케이션과 동시에 진행되므로 STW가 일어나지 않습니다.

마킹이 끝나면 다시 STW를 걸고 `gcphase`를 `_GCmarktermination`으로 바꿉니다. 마킹 단계에서 쓴 워커를 정리하고, Pacer가 다음 GC 주기를 계산합니다. Pacer는 힙 크기가 살아남은 힙 크기의 2배에 이르면 다음 GC를 실행합니다. 이 비율은 `GOGC`로 조정할 수 있습니다.

### 객체 정리

정리 단계를 준비하기 위해 `gcphase`를 `_GCoff`로 바꾸고 쓰기 장벽을 끕니다. 그런 다음 STW를 풀고, 검은색이 되지 못한 흰색 객체를 정리합니다. 이때는 고루틴을 멈추지 않고 `mspan`을 병렬로 정리합니다.

## 참고 자료
- [Go](https://github.com/golang/go)
- [Getting to Go: The Journey of Go's Garbage Collector](https://go.dev/blog/ismmkeynote)
- [A Guide to the Go Garbage Collector](https://tip.golang.org/doc/gc-guide)
- [A visual guide to Go Memory Allocator from scratch (Golang)](https://medium.com/@ankur_anand/a-visual-guide-to-golang-memory-allocator-from-ground-up-e132258453ed)
- [Request Oriented Collector (ROC) Algorithm](http://golang.org/s/gctoc)
- [Go/Golang Memory Management](https://syntaxsugar.tistory.com/entry/Golang-Memory-Management)
