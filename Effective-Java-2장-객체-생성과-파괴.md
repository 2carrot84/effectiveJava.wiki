### 생성자 대신 정적 팩터리 메소드를 고려하라

- 장점
1. 이름을 가질 수 있다
> 생성자인 BigInteger(int, int, Random) 보다 BigInteger.probablePrime 이 값이 소수인 BigInteger를 반환한다는 의미가 명확하다

> 생성자의 경우 클래스 설명 문서를 참고 하지 않는한 정확한 역활을 파악하기 어렵다

2. 호출될 때마다 인스턴스를 새로 생성하지 않아도 된다
> immutable class는 미리 인스턴스를 생성하거나, 캐싱하여 재활용하여 불필요한 객체 생성을 피할 수 있다

> ex. Boolean.valueOf(boolean) 메소드는 객체를 생성하지 않아도 된다 > 플라이웨이트 패턴과 유사한 기법

3. 반환 타입의 하위 타입 객체를 반환할 수 있는 능력이 있다
> java 8이전에는 인테페이스가 정적 메서드를 가질 수 없어, (인스턴스화 불가인) 동반 클래스를 만들어 정의 하는 것이 관례였다.

> "Type"인 인터페이스를 반환하는 정적 메서드가 필요하면, `"Types"라는 클래스를 생성하여 정적 메서드 구현`

> java 8부터는 인터페이스가 정적 메서드를 가질 수 있다 [interface static method](https://dahyeee.tistory.com/entry/JAVA-interface-default-static%EB%A9%94%EC%86%8C%EB%93%9C)
  