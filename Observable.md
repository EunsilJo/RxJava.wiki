## Observable
1. Observer는 Observable을 구독
2. Observer는 Observable이 배출하는 하나 또는 연속된 항목에 반응
3. Observer의 관찰자를 통해 Observable의 배출 알림을 받아, 동시성 연산을 가능하게함
<img src="http://reactivex.io/assets/operators/legend.png?raw=true" width="600"/>

## Background
* AS-IS
1. 코드의 절차적인 실행(메소드 호출), 순서에 따라 완료
* TO-BE
1. Observer에 의해 임의의 순서에 따라 병렬로 실행, 나중에 연산 후 완료
2. Observable 안에 데이터 조회, 변환 등 메커니즘 정의> Observable 이벤트 발생> Observer의 관찰자 감지, 준비된 연산 실행, 결과 리턴
3. 전체 코드 실행시간 감소, 의존관계가 없는 코드들 실행 시 한번에 여러개 코드 실행

**[리액터 패턴](https://en.wikipedia.org/wiki/Reactor_pattern)

## Establishing Observers
* AS-IS
1. 메소드 호출
2. 메소드로 부터 리턴된 값 저장
3. 리턴된 값과 새로운 값을 사용하여 작업 진행