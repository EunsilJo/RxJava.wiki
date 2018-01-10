## Observable
1. Observer는 Observable을 구독
2. Observer는 Observable이 배출하는 하나 또는 연속된 항목에 반응
3. Observer의 관찰자를 통해 배출 알림을 받아, 동시성 연산을 가능하게함
<img src="http://reactivex.io/assets/operators/legend.png?raw=true" width="600"/>

## Background
1. AS-IS: 코드의 절차적인 실행, 순서에 따라 완료
2. TO-BE: Observer에 의해 임의의 순서에 따라 병렬로 실행, 나중에 연상 후 완료