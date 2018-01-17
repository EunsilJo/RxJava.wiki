## Observable
1. Observer는 Observable을 구독
2. Observer는 Observable이 배출하는 하나 또는 연속된 항목에 반응
3. Observer의 관찰자를 통해 Observable의 배출 알림을 받아, 동시성 연산을 가능하게함
<img src="http://reactivex.io/assets/operators/legend.png?raw=true" width="600"/>

## Background
#### AS-IS
1. 코드의 절차적인 실행(메소드 호출), 순서에 따라 완료
#### TO-BE
1. Observer에 의해 임의의 순서에 따라 병렬로 실행, 나중에 연산 후 완료
2. Observable 안에 데이터 조회, 변환 등 메커니즘 정의> Observable 이벤트 발생> Observer의 관찰자 감지, 준비된 연산 실행, 결과 리턴
3. 전체 코드 실행시간 감소, 의존관계가 없는 코드들 실행 시 한번에 여러개 코드 실행

**[리액터 패턴](https://en.wikipedia.org/wiki/Reactor_pattern)

## Establishing Observers
#### AS-IS
1. 메소드 호출
2. 메소드로 부터 리턴된 값 저장
3. 리턴된 값과 새로운 값을 사용하여 작업 진행
```
// make the call, assign its return value to `returnVal`
returnVal = someMethod(itsParameters);
// do something useful with returnVal
```

#### TO-BE
1. 비동기 메소드 호출로 리턴값을 받아 작업을 진행할 메소드를 정의(Observer의 일부)
2. Observable로 비동기 호출 정의
3. Observer를 subscribing 으로 Observable에 연결, 동시에 Observable의 동작 초기화
4. 필요한 코드를 계속 구현, Observer의 메소드 리턴값 또는 Observable이 배출하는 항목들을 사용해서 연산을 시작
```
// defines, but does not invoke, the Subscriber's onNext handler
// (in this example, the observer is very simple and has only an onNext handler)
def myOnNext = { it -> do something useful with it };
// defines, but does not invoke, the Observable
def myObservable = someObservable(itsParameters);
// subscribes the Subscriber to the Observable, and invokes the Observable
myObservable.subscribe(myOnNext);
// go on about my business
```

## onNext, onCompleted, and onError
#### [Subscribe 메소드](http://reactivex.io/documentation/operators/subscribe.html) 
  * Observer 와 Observable 을 연결

#### Observer 구현 메소드
* onNext
  * Observable 이 새로운 항목들을 파라미터로 배출할 때마다 호출됨
* onError
  * Observable 이 기대하는 데이터가 생성되지 않았거나 다른 이유로 오류 발생 시 호출됨
  * 오류 정보를 저장하고 있는 객체를 파라미터로 전달 받음
  * onNext, OnCompleted 는 더 이상 호출되지 않음
* onCompleted
  * Observable 이 마지막 onNext를 호출한 후 호출됨(오류가 발생하지 않았을 경우)

#### [Observable Contract](http://reactivex.io/documentation/contract.html)
1. onNext는 0번 이상 호출 가능
2. 이 후 onCompleted 또는 onError 둘 중 하나를 마지막으로 호출(모두를 호출하지 않음)
3. onNext 호출 - "emissions" / onCompleted 호출 - "notifications"
```
def myOnNext     = { item -> /* do something useful with item */ };
def myError      = { throwable -> /* react sensibly to a failed call */ };
def myComplete   = { /* clean up after the final response */ };
def myObservable = someMethod(itsParameters);
myObservable.subscribe(myOnNext, myError, myComplete);
// go on about my business
```

## Unsubscribing
#### Subscriber (Observer 인터페이스)
* unsubscribe 메소드 제공
  * 연산자 체인을 통해 체인 안에 연결된 링크들을 끊어 버림
* Observer 가 더이상 구독을 원하지 않는 Observable 을 구독 해지
* 구독 중인 Observer 가 없다면 Observable 은 새로운 항목을 배출하지 않음

## Some Notes on Naming Conventions
* ReactiveX를 구현하는 언어들은 각각의 특징을 가짐
* 강제성 규칙이 존재하지는 않지만, 언어별 구현체 간에 공통적으로 유지해야하는 많은 명명 규칙 존재

## Hot and Colde Observables
#### Hot Observable
* 생성되자 마자 항목 배출
#### Cold Observable
* Observer 가 구독해야 항목 배출
#### Connectable Oservable
* (Observer 의 구독 여부와 상관 없이) [Connect](http://reactivex.io/documentation/ko/operators/connect.html) 메소드가 호출되기 전까지 항목들을 배출하지 않음

## Composition via Observable Operators
* 리액티브 확장(reactive extensions; ReactiveX)의 연산자들은 Observable 이 배출하는 연속된 항목들을 변환, 결합, 조작하는 기능 제공
* 연속된 비동기 호출을 구성할 수 있음, 기존 중첩된 콜백 핸들러의 단점을 해결

#### Observable 생성
`Create` `Defer` `Empty`/`Never`/`Throw` `From` `Interval` `Just` `Range` `Repeat` `Start` `Timer`

#### Observable 항목 변환
`Buffer` `FlatMap` `GroupBy` `Map` `Scan` `Window`

#### Observable 필터
`Debounce` `Distinct` `ElementAt` `Filter` `First` `IgnoreElements` `Last` `Sample` `Skip` `SkipLast` `Take` `TakeLast`

#### Observable 결합
`And`/`Then`/`When` `CombineLatest` `Join` `Merge` `StartWith` `Switch` `Zip`

#### 오류 처리 연산자
`Catch` `Retry`

#### 유틸리티 연산자
`Delay` `Do` `Materialize`/`Dematerizlize` `ObserveOn` `Serialize` `Subscribe` `SubscribeOn` `TimeInterval` `Timeout` `Timestamp` `Using`

#### 조건 및 Boolean 연산자
`All` `Amb` `Contains` `DefaultIfEmpty` `SequenceEqual` `SkipUntil` `SkipWhile` `TakeUntil` `TakeWhile`

#### 수학과 조합 연산자
`Average` `Concat` `Count` `Max` `Min` `Reduce` `Sum`

#### 변환 Observable
`To`

#### 연결가능한 Observable 연산자
`Connect` `Publish` `RefCount` `Replay`

#### backpressure 연산자
`특정 제어흐름 원칙들을 적용하는 다양한 연산자들`

## Chaining Operators
대부분의 연산자들은 Observable 상에서 동작하고 Observable 을 리턴

#### 연산자 체인
* 연산자들을 하나의 Observable 에 적용하고 또 다음 연산자에 다시 적용, 이전 연산자가 리턴한 Observable 을 기반으로 실행, 변경
* **호출 순서**에 영향 받음 (연산자의 호출 순서가 문제 되지 않는 Builder Pattern 과 달리)
