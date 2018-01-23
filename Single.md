## Single
* Observable 의 한 형태, onSuccess, onError 메소드 중 하나만, 한번만 호출, 메소드가 호출되면 생명주기 끝남, 구독 종료됨
* Observable - 존재하지 않는 곳에서부터 무한대까지의 임의 연속 값 배출
#### Observable
* onNext, onError, onCompleted
#### Single
* onSuccess - 배출하는 하나의 값 전달
* onError - 항목을 배출할 수 없을 때 Throwable 전달

## Composition via Single Operators
다양한 연산자 제공, Observable 영역, Single 영역을 연결하는 연산자도 있음

#### marble diagram
<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.legend.png" width="600"/>

#### compose (return Single)
사용자 정의 연산자를 만들 수 있음

#### concat, concatWith (return Observable)
여러 개의 Single이 배출한 항목들을 Observable이 배출하는 형태로 변환

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.concat.png" width="300"/> <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.concatWith.png" width="300"/>

#### create (return Single)
Subscriber 메소드 호출을 통해 Single 생성

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.create.png" width="300"/>

#### delay (return Single)
Single 항목 배출을 명시된 시간 만큼 미룸

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.delay.png" width="300"/> <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.delay.s.png" width="300"/>

#### doOnError (return Single)
onError 메소드가 호출될 때, 지정한 메소드를 실행하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.doOnError.png" width="300"/>

#### doOnSuccess (return Single)
onSuccess 메소드가 호출될 때, 지정한 메소드를 실행하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.doOnSuccess.png" width="300"/>

#### error (return Single)
오류 구독자에게 즉시 오류가 발생했음을 알리는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.error.png" width="300"/>

#### flatMap (return Single)
Single 이 배출하는 항목에 적용된 함수의 결과를 담은 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.flatMap.png" width="300"/>

#### flatMapObservable (return Observable)
Single 이 배출하는 항목에 적용된 함수의 결과를 담은 Observable 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.flatMapObservable.png" width="300"/>

#### from (return Single)
Future 를 Single 로 변환

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.from.Future.png" width="300"/>
 <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.from.Future.s.png" width="300"/>

#### just (return Single)
명시한 항목을 배출하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.just.png" width="300"/>

#### map (return Single)
source Single 이 배출하는 항목에 적용된 함수의 결과를 담은 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.map.png" width="300"/>

#### merge (return Single)
두번째 Single 을 배출하는 Single 을 전달 받은 후, 두번째 Single 이 배출한 항목을 배출하는 Single 리턴

#### merge, mergeWith (return Observable)
여러 Single 이 배출한 항목들을 머지 후 Observable 을 리턴, 리턴된 Observable 은 merge된 Single 들의 항목들을 배출

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.merge.oo.png" width="300"/> <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.merge.png" width="300"/>

#### observerOn (return Single)
특정 Scheduler 상에서 구독자 메소드를 호출하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.observeOn.png" width="300"/>

#### onErrorReturn (return Single)
명시된 항목을 배출하는 Single 을 오류를 보내는 Single 로 변환

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.onErrorReturn.png" width="300"/>

#### subscribeOn (return Single)
특정 Scheduler 상에서 동작하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.subscribeOn.png" width="300"/>

#### timeout (return Single)
특정 시간 동안 source Single 이 항목을 배출하지 못하면 오류를 보내는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.timeout.1.png" width="300"/> <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.timeout.1s.png" width="300"/>

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.timeout.2.png" width="300"/> <img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.timeout.2s.png" width="300"/>

#### toSingle (return Single)
항목 하나를 배출하는 Observable 을 Single 로 변환

#### toObservable (return Observable)
Single 을 Observable 로 변환, 변환된 Observable 은 Single 이 배출할 항목을 배출한 후 종료

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.toObservable.png" width="300"/>

#### zip, zipWith (return Single)
두 개 이상의 Single 들이 배출 항목이 적용된 함수의 결과를 담은 항목 하나를 배출하는 Single 리턴

<img src="https://raw.github.com/wiki/ReactiveX/RxJava/images/rx-operators/Single.zip.png" width="300"/>