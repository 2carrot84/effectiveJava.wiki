### item 3. private 생성자나 enum 으로 싱글턴임을 보증하라

싱글턴 : 인스턴스를 오직 하나만 생성할 수 있는 클래스
 - 단점 : 싱글턴을 사용하는 클라이언트를 테스트하기가 어렵다

1. public static final 필드 방식의 싱글턴
```java
public class Elvis {
	public static final Elvis INSTANCE = new Elvis();
	private Elvis() {}
}
```
> Elvis.INSTANCE를 초기화할 때 딱 한 번만 호출되고, 전체 시스템에서 하나 뿐임이 보장됨  
> 장점 : 해당 클래스가 싱글텀임이 명백히 드러남, 간결한 코드

2. 정적 팩토리 방식의 싱글턴
```java
public class Elvis {
	private static final Elvis INSTANCE = new Elvis();
	private Elvis() {}
	public static Elvis getInstance() { return INSTANCE; }
}
```
> Elvis.getInstance는 항상 같은 객체의 참조를 반환  
> 장점 :  
> API를 바꾸지 않고도 싱글턴이 아니게 변견할 수 있다  
> 정적 팩토리를 제네릭 싱글턴 팩터리로 만들 수 있다  
> 정적 팩토리의 메소드 참조를 공급자로 사용할 수 있다

- 예외 : 리플렉션을 AccessibleObject.setAccessible 을 사용해 private 생성자를 호출할 수 있다.
- 싱글턴 클래스의 직렬화
> 직렬화된 인스턴스를 역직렬화할 때마다 새로운 인스턴스가 만들어지지 않게 하려면 readResolve 메서드를 제공 해야 한다.
```java
private Object readResolve() {
	return INSTANCE;
}
```
> 참고 URL : [자바 직렬화: readResolve와 writeReplace](https://madplay.github.io/post/what-is-readresolve-method-and-writereplace-method)

3. ENUM 타입을 선언
```java
public enum ElvisEnum {
	INSTANCE;
}
```
> 장점 : 간결하고, 추가 노력 없이 직렬활 가능(Enum은 항상 하나의 인스턴스만 생성), 리플렉션 공격에도 방어 가능
> 단, 싱글텀이 Enum 외의 클래스를 상속해야 한다면 이 방법은 사용할 수 없다 