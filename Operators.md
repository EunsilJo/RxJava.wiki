## Introduction
* 언어별 다양한 연산자 제공
* 공통 제공 연산자 + 특정 구현체에서만 제공하는 연산자

## Chaining Operators
* 대부분의 연산자들은 Observable 상에서 동작하고 Observable 을 리턴함
* 순서대로 실행되어야 함(호출 순서에 따라 실행결과가 달라짐)

## The Operators of ReactiveX
1. [카테고리 별 연산자](http://reactivex.io/documentation/ko/operators.html#categorized)
2. [Observable 연산자 결정 트리](http://reactivex.io/documentation/ko/operators.html#tree)
3. [Observable 연산자 리스트](http://reactivex.io/documentation/ko/operators.html#alphabetical)

## Implementing Your Own Operators
#### Implementing Your Own Operators
* Observable 이 배출 항목에 반응하지 않는 경우, create() 메소드 사용
* Observable 이 배출 항목에 반응하는 경우, 사용자 정의 연산자 구현

#### Chaining Your Custom Operators with Standard RxJava Operators
RxJava 연산자 lift()와 사용자 정의 연산자(myOperator)
```
Observable foo = barObservable.ofType(Integer).map({it*2}).lift(new myOperator<T>()).map({"transformed by myOperator: " + it});
```

#### Implementing Your Operator
Operator 인터페이스를 구현하는 public 클래스로 선언
```
public class myOperator<T> implements Operator<T> {
  public myOperator( /* 필요한 파라미터 선언 */ ) {
    /* 필요한 초기화 코드 구현 */
  }

  @Override
  public Subscriber<? super T> call(final Subscriber<? super T> s) {
    return new Subscriber<t>(s) {
      @Override
      public void onCompleted() {
        /* onCompleted 시에 필요한 코드를 구현하거나 완료 알림을 그냥 지나친다: */
        if(!s.isUnsubscribed()) {
          s.onCompleted();
        }
      }

      @Override
      public void onError(Throwable t) {
        /* onError 시에 필요한 코드를 구현하거나 오류 알림을 그냥 지나친다: */
        if(!s.isUnsubscribed()) {
          s.onError(t);
        }
      }

      @Override
      public void onNext(T item) {
        /* 이 예제는 전달된 항목을 간단히 변환한 후 전달하는 코드를 구현한다 */
        if(!s.isUnsubscribed()) {
          transformedItem = myOperatorTransformOperation(item);
          s.onNext(transformedItem);
        }
      }
    };
  }
}
```

#### Other Considerations
* 구독자에게 항목을 배출하기 전에 구독자의 isUnsubscribed() 상태 체크
* 구현할 연산자는 구독자의
  * onNext() 메소드 다수 호출 가능, 중복 호출 불가
  * onCompleted() 나 onError() 중 하나를 호출, 둘다 호출 불가
  * 위 두 원칙을 보장할 수 없다면 serialize() 연산자 호출 추가
* 연산자 내 blocking 방식 사용 하지 않음
* 새로운 연산자 구현보다 기존의 확장 가능한 연산자 결합 구현
  * first() 연산자: take(1), single() 사용
  * ignoreElements() 연산자: filter(alwaysFalse()) 사용
  * reduce(a) 연산자: scan(a), last() 사용
* 오류 방어 코드 구현, 오류 발생 시 onError() 메소드 호출 필요
* 오류 우선 체크 배출, 이 후 다른 항목 배출
* 구현한 연산자의 "backpressure" 전략 체크 필요