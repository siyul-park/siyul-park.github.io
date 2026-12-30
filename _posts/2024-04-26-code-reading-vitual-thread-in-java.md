---
title: "코드로 읽는 가상 스레드"
date: 2024-04-26 12:00:00 +0900
categories: "system"
tags: ["system", "java"]
---

JDK 21에서 가상 스레드가 정식 기능이 되었습니다. 그전까지는 OS 스레드를 직접 만들어 유저 스레드에 매핑하는 플랫폼 스레드를 썼습니다.

서버 애플리케이션은 전통적으로 독립적인 요청마다 스레드를 하나씩 할당했습니다. 이 방식은 애플리케이션과 플랫폼의 동시성 단위가 일치해 이해하기도, 분석하기도 쉽습니다.

하지만 요청이 늘면 스레드도 함께 늘어납니다. OS 스레드는 비싸기 때문에 CPU나 네트워크 연결 같은 다른 자원이 바닥나기 전에 스레드 수가 먼저 한계에 이르는 일이 많았습니다. 스레드가 너무 많아지면 자원을 얻으려는 경쟁이 심해져 컨텍스트 스위칭이 과도하게 일어나기도 했습니다.

그래서 스레드 수를 최대한 적게 유지하려고 스레드 풀을 쓰기 시작했습니다. 한 스레드가 요청을 처음부터 끝까지 맡는 대신, I/O 작업이 끝나기를 기다리는 동안 스레드를 풀에 반환해 다른 요청을 처리하게 합니다. 덕분에 많은 작업을 동시에 처리할 수 있게 되었지만, 그 대신 코드를 비동기 스타일로 작성해야 했습니다.

비동기 스타일에서는 콜백이나 반응형처럼 기존과는 다른 방식으로 코드를 짜야 합니다. 스택을 추적할 컨텍스트가 없고, 디버거로 한 단계씩 따라가기도 어렵습니다. 어떤 호출자 때문에 작업 비용이 들었는지 알 수 없어 프로파일링도 까다롭습니다.

가상 스레드가 나오면서, 익숙한 프로그래밍 방식은 그대로 두고 비용만 줄일 수 있게 되었습니다. 스레드 풀을 쓰는 것과 비슷하지만, 플랫폼이 지원하는 기능과 훨씬 긴밀하게 통합되어 있습니다.

사실 JVM에 가상 스레드 같은 개념이 나온 것은 이번이 처음이 아닙니다. JVM 1.3 이전에는 일부 OS에서 Green Thread를 쓰기도 했습니다. Java 21에서 안정화된 가상 스레드와 달리, Green Thread는 단 하나의 플랫폼 스레드에 여러 유저 스레드를 할당했습니다. 그래서 프로세서의 코어가 늘어나도 플랫폼 스레드 수는 늘어나지 않았고, 가상 스레드와 달리 유저 스레드가 멈추면 플랫폼 스레드도 함께 멈췄습니다. Green Thread는 주로 플랫폼 스레드를 만들기 어려운 환경에서 쓰였지만, 멀티 코어 프로세서가 널리 퍼지면서 점차 사라졌습니다.

## 가상 스레드의 상태

새로 나온 가상 스레드는 9가지 상태를 오가며, 플랫폼 스레드에 마운트되어 작업을 처리합니다. 플랫폼 스레드 하나가 여러 가상 스레드를 처리할 수 있습니다.

- `NEW`: 스레드가 만들어졌지만 아직 시작하지 않은 초기 상태입니다. `Thread.start` 메소드를 호출하면 `STARTED` 상태가 됩니다.
- `STARTED`: 스레드가 시작되었지만 아직 실행되지 않은 상태입니다. 실행에 실패하면 `TERMINATED`, 성공하면 `RUNNING` 상태가 됩니다.
- `RUNNING`: 스레드가 실행 중인 상태입니다. 플랫폼 스레드에서 언마운트하려고 하면 `PARKING` 상태가 됩니다. `Thread.yield` 메소드를 호출하면 `YIELDING` 상태가 될 수 있습니다.
- `PARKING`: 언마운트하는 중인 상태입니다. 내부에서 호출한 `Continuation.yield`가 성공하면 `PARKED`, 실패하면 `PINNED` 상태가 됩니다.
- `PARKED`: 언마운트된 상태입니다. `unpark` 메소드가 호출되거나 인터럽트가 걸리면 `RUNNABLE` 상태가 됩니다.
- `PINNED`: 마운트되어 있지만 실행되지는 않는 상태입니다. `unpark` 메소드가 호출되거나 인터럽트가 걸리면 같은 플랫폼 스레드에서 이어서 실행되어 `RUNNING` 상태가 됩니다.
- `RUNNABLE`: 실행할 수 있지만 플랫폼 스레드에 마운트되지 않아 아직 실행되지 않은 상태입니다. 실행되면 `RUNNING` 상태가 됩니다.
- `YIELDING`: 스레드가 양보하려는 상태입니다. `Thread.yield` 호출이 성공하면 `RUNNABLE` 상태가 되고, 실패하면 `RUNNING` 상태로 남습니다.
- `TERMINATED`: 스레드가 종료된 상태입니다.

## 가상 스레드의 실행

가상 스레드를 실행하면 상태가 `NEW`에서 `STARTED`로 바뀌고, 실행할 작업이 스케줄러의 작업 큐에 들어갑니다.

```java
void start(ThreadContainer container) {
    if (!compareAndSetState(NEW, STARTED)) {
        throw new IllegalThreadStateException("Already started");
    }

    // bind thread to container
    assert threadContainer() == null;
    setThreadContainer(container);

    // start thread
    boolean addedToContainer = false;
    boolean started = false;
    try {
        container.onStart(this);  // may throw
        addedToContainer = true;

        // scoped values may be inherited
        inheritScopedValueBindings(container);

        // submit task to run thread
        submitRunContinuation();
        started = true;
    } finally {
        if (!started) {
            setState(TERMINATED);
            afterTerminate(addedToContainer, /*executed*/false);
        }
    }
}
```

기본 스케줄러는 `ForkJoinPool`이며, 모든 가상 스레드가 이 풀을 공유합니다. `ForkJoinPool`에서는 여러 플랫폼 스레드가 작업 큐 하나를 공유하고, 각 스레드는 공용 큐에 들어온 작업을 자기 내부 큐로 가져가 처리합니다. 처리할 작업이 없는 스레드는 다른 스레드의 큐에서 작업을 가져와 처리합니다. 스레드 하나로 처리하기 어려운 큰 작업은 작은 작업 여러 개로 나눠 처리한 뒤 결과를 합칩니다.

```java
private static final ForkJoinPool DEFAULT_SCHEDULER = createDefaultScheduler();
    
private void submitRunContinuation() {
    try {
        scheduler.execute(runContinuation);
    } catch (RejectedExecutionException ree) {
        submitFailed(ree);
        throw ree;
    }
}
```

`ForkJoinPool`에 등록된 `runContinuation`은 스레드 상태를 `RUNNING`으로 바꾸고, 실행할 작업이 담긴 `VThreadContinuation`을 실행합니다. `VThreadContinuation`은 실행할 작업과 실행에 필요한 컨텍스트 정보를 저장해 두고, 멈춘 작업을 이어서 실행할 수 있게 합니다.

```java
private void runContinuation() {
    // the carrier must be a platform thread
    if (Thread.currentThread().isVirtual()) {
        throw new WrongThreadException();
    }

    // set state to RUNNING
    int initialState = state();
    if (initialState == STARTED && compareAndSetState(STARTED, RUNNING)) {
        // first run
    } else if (initialState == RUNNABLE && compareAndSetState(RUNNABLE, RUNNING)) {
        // consume parking permit
        setParkPermit(false);
    } else {
        // not runnable
        return;
    }

    // notify JVMTI before mount
    notifyJvmtiMount(/*hide*/true);

    try {
        cont.run(); // cont: VThreadContinuation
    } finally {
        if (cont.isDone()) {
            afterTerminate();
        } else {
            afterYield();
        }
    }
}
```

실제 작업은 `VirtualThread`의 `run` 메소드가 실행합니다. 이 메소드는 플랫폼 스레드에 가상 스레드를 마운트하고, 필요한 컨텍스트를 바인딩한 다음 작업을 실행합니다. 이렇게 가상 스레드가 마운트된 플랫폼 스레드를 `carrier thread`라고 부릅니다.

```java
private static class VThreadContinuation extends Continuation {
    VThreadContinuation(VirtualThread vthread, Runnable task) {
        super(VTHREAD_SCOPE, wrap(vthread, task));
    }
    @Override
    protected void onPinned(Continuation.Pinned reason) {
        if (TRACE_PINNING_MODE > 0) {
            boolean printAll = (TRACE_PINNING_MODE == 1);
            PinnedThreadPrinter.printStackTrace(System.out, printAll);
        }
    }
    private static Runnable wrap(VirtualThread vthread, Runnable task) {
        return new Runnable() {
            @Hidden
            public void run() {
                vthread.run(task);
            }
        };
    }
}
```

```java
private void run(Runnable task) {
    assert state == RUNNING;

    // first mount
    mount();
    notifyJvmtiStart();

    // emit JFR event if enabled
    if (VirtualThreadStartEvent.isTurnedOn()) {
        var event = new VirtualThreadStartEvent();
        event.javaThreadId = threadId();
        event.commit();
    }

    Object bindings = scopedValueBindings();
    try {
        runWith(bindings, task);
    } catch (Throwable exc) {
        dispatchUncaughtException(exc);
    } finally {
        try {
            // pop any remaining scopes from the stack, this may block
            StackableScope.popAll();

            // emit JFR event if enabled
            if (VirtualThreadEndEvent.isTurnedOn()) {
                var event = new VirtualThreadEndEvent();
                event.javaThreadId = threadId();
                event.commit();
            }

        } finally {
            // last unmount
            notifyJvmtiEnd();
            unmount();

            // final state
            setState(TERMINATED);
        }
    }
}
```

## 가상 스레드의 양보와 대기

가상 스레드에서 `Thread.yield`나 `Thread.sleep`을 호출하면, 그 연산은 `VirtualThread`가 처리합니다.

```java
public static void yield() {
    if (currentThread() instanceof VirtualThread vthread) {
        vthread.tryYield();
    } else {
        yield0();
    }
}
```

`tryYield`는 `yieldContinuation`을 호출해 스레드를 잠시 멈추고 언마운트합니다.

```java
void tryYield() {
    assert Thread.currentThread() == this;
    setState(YIELDING);
    boolean yielded = false;
    try {
        yielded = yieldContinuation();  // may throw
    } finally {
        assert (Thread.currentThread() == this) && (yielded == (state() == RUNNING));
        if (!yielded) {
            assert state() == YIELDING;
            setState(RUNNING);
        }
    }
}
```

`LockSupport.park` 등으로 가상 스레드가 잠시 멈출 때는 `VirtualThread`의 `park`가 호출됩니다. 이때도 상태를 `PARKING`으로 바꾸고 스레드를 언마운트합니다. 언마운트하지 못하면 `PINNED` 상태가 되어 플랫폼 스레드와 함께 멈춥니다.

```java
void park() {
    assert Thread.currentThread() == this;

    // complete immediately if parking permit available or interrupted
    if (getAndSetParkPermit(false) || interrupted)
        return;

    // park the thread
    boolean yielded = false;
    setState(PARKING);
    try {
        yielded = yieldContinuation();  // may throw
    } finally {
        assert (Thread.currentThread() == this) && (yielded == (state() == RUNNING));
        if (!yielded) {
            assert state() == PARKING;
            setState(RUNNING);
        }
    }

    // park on the carrier thread when pinned
    if (!yielded) {
        parkOnCarrierThread(false, 0);
    }
}

private void parkOnCarrierThread(boolean timed, long nanos) {
    assert state() == RUNNING;

    VirtualThreadPinnedEvent event;
    try {
        event = new VirtualThreadPinnedEvent();
        event.begin();
    } catch (OutOfMemoryError e) {
        event = null;
    }

    setState(PINNED);
    try {
        if (!parkPermit) {
            if (!timed) {
                U.park(false, 0);
            } else if (nanos > 0) {
                U.park(false, nanos);
            }
        }
    } finally {
        setState(RUNNING);
    }

    // consume parking permit
    setParkPermit(false);

    if (event != null) {
        try {
            event.commit();
        } catch (OutOfMemoryError e) {
            // ignore
        }
    }
}
```

`U.park`는 가상 스레드를 플랫폼 스레드에서 언마운트하지 않고 고정한 채로 멈춥니다. 반면 `yieldContinuation`은 가상 스레드를 실행 중인 플랫폼 스레드에서 언마운트한 뒤 잠시 멈추고, 플랫폼 스레드를 스레드 풀에 반환합니다. `U.park`를 쓰면 마운트한 스레드를 계속 차지하기 때문에, `yieldContinuation`이 실패했을 때만 씁니다.

```java
@Deprecated(since="22", forRemoval=true)
@ForceInline
public void park(boolean isAbsolute, long time) {
    theInternalUnsafe.park(isAbsolute, time);
}

private boolean yieldContinuation() {
    // unmount
    notifyJvmtiUnmount(/*hide*/true);
    unmount();
    try {
        return Continuation.yield(VTHREAD_SCOPE);
    } finally {
        // re-mount
        mount();
        notifyJvmtiMount(/*hide*/false);
    }
}
```

```java
@ChangesCurrentThread
@ReservedStackAccess
private void unmount() {
    // set Thread.currentThread() to return the platform thread
    Thread carrier = this.carrierThread;
    carrier.setCurrentThread(carrier);

    // break connection to carrier thread, synchronized with interrupt
    synchronized (interruptLock) {
        setCarrierThread(null);
    }
    carrier.clearInterrupt();

    // notify JVMTI after unmount
    notifyJvmtiUnmount(/*hide*/false);
}

private void setCarrierThread(Thread carrier) {
    // U.putReferenceRelease(this, CARRIER_THREAD, carrier);
    this.carrierThread = carrier;
}
```

`yieldContinuation`이 호출하는 `Continuation.yield`는 `doYield`로 스레드를 잠시 멈춥니다. `doYield`는 네이티브 메소드로 선언되어 있지만, JNI로 연결된 함수 대신 JVM이 직접 생성한 코드가 실행됩니다.

```java
public static boolean yield(ContinuationScope scope) {
    Continuation cont = JLA.getContinuation(currentCarrierThread());
    Continuation c;
    for (c = cont; c != null && c.scope != scope; c = c.parent)
        ;
    if (c == null)
        throw new IllegalStateException("Not in scope " + scope);

    return cont.yield0(scope, null);
}

private boolean yield0(ContinuationScope scope, Continuation child) {
    if (scope != this.scope)
        this.yieldInfo = scope;
    int res = doYield();
    U.storeFence(); // needed to prevent certain transformations by the compiler

    assert scope != this.scope || yieldInfo == null : "scope: " + scope + " this.scope: " + this.scope + " yieldInfo: " + yieldInfo + " res: " + res;
    assert yieldInfo == null || scope == this.scope || yieldInfo instanceof Integer : "scope: " + scope + " this.scope: " + this.scope + " yieldInfo: " + yieldInfo + " res: " + res;

    if (child != null) { // TODO: ugly
        if (res != 0) {
            child.yieldInfo = res;
        } else if (yieldInfo != null) {
            assert yieldInfo instanceof Integer;
            child.yieldInfo = yieldInfo;
        } else {
            child.yieldInfo = res;
        }
        this.yieldInfo = null;
    } else {
        if (res == 0 && yieldInfo != null) {
            res = (Integer)yieldInfo;
        }
        this.yieldInfo = null;

        if (res == 0)
            onContinue();
        else
            onPinned0(res);
    }
    assert yieldInfo == null;

    return res == 0;
}
```

`doYield`는 `freeze`를 호출해 현재 스택을 힙에 복사해 둡니다.

```
Thread-stack layout on freeze/thaw.
See corresponding stack-chunk layout in instanceStackChunkKlass.hpp

            +----------------------------+
            |      .                     |
            |      .                     |
            |      .                     |
            |   carrier frames           |
            |                            |
            |----------------------------|
            |                            |
            |    Continuation.run        |
            |                            |
            |============================|
            |    enterSpecial frame      |
            |  pc                        |
            |  rbp                       |
            |  -----                     |
        ^   |  int argsize               | = ContinuationEntry
        |   |  oopDesc* cont             |
        |   |  oopDesc* chunk            |
        |   |  ContinuationEntry* parent |
        |   |  ...                       |
        |   |============================| <------ JavaThread::_cont_entry = entry->sp()
        |   |  ? alignment word ?        |
        |   |----------------------------| <--\
        |   |                            |    |
        |   |  ? caller stack args ?     |    |   argsize (might not be 2-word aligned) words
Address |   |                            |    |   Caller is still in the chunk.
        |   |----------------------------|    |
        |   |  pc (? return barrier ?)   |    |  This pc contains the return barrier when the bottom-most frame
        |   |  rbp                       |    |  isn't the last one in the continuation.
        |   |                            |    |
        |   |    frame                   |    |
        |   |                            |    |
            +----------------------------|     \__ Continuation frames to be frozen/thawed
            |                            |     /
            |    frame                   |    |
            |                            |    |
            |----------------------------|    |
            |                            |    |
            |    frame                   |    |
            |                            |    |
            |----------------------------| <--/
            |                            |
            |    doYield/safepoint stub  | When preempting forcefully, we could have a safepoint stub
            |                            | instead of a doYield stub
            |============================| <- the sp passed to freeze
            |                            |
            |  Native freeze/thaw frames |
            |      .                     |
            |      .                     |
            |      .                     |
            +----------------------------+
```

```c++
// Entry point to freeze. Transitions are handled manually
// Called from gen_continuation_yield() in sharedRuntime_<cpu>.cpp through Continuation::freeze_entry();
template<typename ConfigT>
static JRT_BLOCK_ENTRY(int, freeze(JavaThread* current, intptr_t* sp))
  assert(sp == current->frame_anchor()->last_Java_sp(), "");

  if (current->raw_cont_fastpath() > current->last_continuation()->entry_sp() || current->raw_cont_fastpath() < sp) {
    current->set_cont_fastpath(nullptr);
  }

  return ConfigT::freeze(current, sp);
JRT_END
```

## 가상 스레드의 재개

가상 스레드를 다시 실행할 때는 `unpark` 메소드를 호출합니다. 아래 코드는 JDK 22의 코드이며, 여기에 나오는 `UNPARKED`는 앞에서 설명한 JDK 21의 상태 가운데 `unpark`된 뒤의 `RUNNABLE`에 해당합니다.

`unpark`는 상태를 `UNPARKED`로 바꾸고 `submitRunContinuation`을 호출해 작업을 스케줄러에 다시 등록합니다. 등록된 작업이 실행되면 상태가 `RUNNING`으로 바뀌고, 가상 스레드는 플랫폼 스레드에 다시 마운트되어 컨텍스트를 불러옵니다. 상태가 `PINNED`라면 스레드가 이미 마운트되어 있으므로, 그 스레드를 그대로 재개합니다.

```java
void unpark() {
    Thread currentThread = Thread.currentThread();
    if (!getAndSetParkPermit(true) && currentThread != this) {
        int s = state();
        boolean parked = (s == PARKED) || (s == TIMED_PARKED);
        if (parked && compareAndSetState(s, UNPARKED)) {
            if (currentThread instanceof VirtualThread vthread) {
                vthread.switchToCarrierThread();
                try {
                    submitRunContinuation();
                } finally {
                    switchToVirtualThread(vthread);
                }
            } else {
                submitRunContinuation();
            }
        } else if ((s == PINNED) || (s == TIMED_PINNED)) {
            // unpark carrier thread when pinned
            notifyJvmtiDisableSuspend(true);
            try {
                synchronized (carrierThreadAccessLock()) {
                    Thread carrier = carrierThread;
                    if (carrier != null && ((s = state()) == PINNED || s == TIMED_PINNED)) {
                        U.unpark(carrier);
                    }
                }
            } finally {
                notifyJvmtiDisableSuspend(false);
            }
        }
    }
}
```

## 플랫폼 스레드가 함께 멈추는 경우

많은 연산이 가상 스레드를 지원하지만, 일부 연산은 플랫폼 스레드까지 함께 멈추게 합니다. 동기 시스템 콜을 호출할 때뿐 아니라 `synchronized`를 쓰거나 네이티브 함수를 호출하는 동안 가상 스레드가 멈출 때도 플랫폼 스레드가 함께 멈춥니다. 이런 연산 가운데 일부는 스레드 풀의 플랫폼 스레드 수를 잠시 늘려 플랫폼 스레드가 부족해지지 않게 합니다. 하지만 `synchronized`나 네이티브 함수 때문에 가상 스레드가 플랫폼 스레드에 고정된 경우에는 대개 스레드 수를 늘리지 않습니다. 그래서 `synchronized`를 많이 쓰던 `Spring`이나 `MySQL` 같은 라이브러리는 이를 `ReentrantLock`으로 바꿔 가고 있습니다.

## 참고 문서
- [openjdk](https://github.com/openjdk/jdk)
- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [Java의 미래, Virtual Thread](https://techblog.woowahan.com/15398/)
- [Virtual Thread의 기본 개념 이해하기](https://d2.naver.com/helloworld/1203723)
- [Green Threads vs Non Green Threads](https://stackoverflow.com/questions/5713142/green-threads-vs-non-green-threads)
