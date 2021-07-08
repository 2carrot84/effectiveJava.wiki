### item 4. 인스턴스화를 막으려거든 private 생성자를 사용하라

- 정적 멤버만 담은 유틸리티 클래스(java.lang.Math, java.util.Arrays, java.util.Collections ..)는 인스턴스로 만들려고 설계한게 아니다   
> 해당 경우 생성자를 명시하지 않으면 컴파일러가 자동으로 매개변수를 받지 않는 public 생성자를 만들어준다.
> private 생성자를 추가하면 클래스의 인스턴스화를 막을 수 있다   
> 상속을 불가능하게 하는 효과도 있다
스크린샷 2021-07-08 오후 2.38.50.png


```java
public class UtilityClass {
	// 기본 생성자가 만들어지는 것을 막는다(인스턴스화 방지용)
	private UtilityClass() {
		throw new AssertionError();
	}

	public static void getVoid() {
	}

	public static void main(String[] args) {
		UtilityClass.getVoid();
		// UtilityClass utilityClass = new UtilityClass(); // private 생성자 명시할 경우 컴파일 에러
	}
}
```