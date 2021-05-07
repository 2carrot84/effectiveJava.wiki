### item 1. 생성자 대신 정적 팩터리 메소드를 고려하라

- 장점
1. 이름을 가질 수 있다
> 생성자인 BigInteger(int, int, Random) 보다 BigInteger.probablePrime 이 값이 소수인 BigInteger를 반환한다는 의미가 명확하다

> 생성자의 경우 클래스 설명 문서를 참고 하지 않는한 정확한 역활을 파악하기 어렵다

2. 호출될 때마다 인스턴스를 새로 생성하지 않아도 된다
> immutable class는 미리 인스턴스를 생성하거나, 캐싱하여 재활용하여 불필요한 객체 생성을 피할 수 있다

> ex. Boolean.valueOf(boolean) 메소드는 객체를 생성하지 않아도 된다 > 플라이웨이트 패턴과 유사한 기법

3. 반환 타입의 하위 타입 객체를 반환할 수 있는 능력이 있다
> 인터페이스를 정적 팩터리 메서드의 반환 타입으로 사용하여 엄청난 유연성 제공

> java 8이전에는 인테페이스가 정적 메서드를 가질 수 없어, (인스턴스화 불가인) 동반 클래스를 만들어 정의 하는 것이 관례였다.

> "Type"인 인터페이스를 반환하는 정적 메서드가 필요하면, `"Types"라는 클래스를 생성하여 정적 메서드 구현`

> java 8부터는 인터페이스가 정적 메서드를 가질 수 있다 [interface static method](https://dahyeee.tistory.com/entry/JAVA-interface-default-static%EB%A9%94%EC%86%8C%EB%93%9C)

> java 8은 인터페이스에서 public 정적 멤버만 허용, java 9에서는 private 정적 메서드 까지 허락, 정적 필드와 정적 멤버 클래스는 여전히 public만 허용

4. 입력 매개변수에 따라 매번 다른 클래스이 객체를 반환할 수 있다
> 반환 타입의 하위 타입이기만 하면 어떤 클래스의 객체를 반환하든 상관없다

> ex. EnumSet abstract class로 생성자를 제공 하지 않고, noneOf 정적 메소드를 통해 상황에 맞는 클래스 생성하여 반환 [참고URL](https://siyoon210.tistory.com/152)
```java
public abstract class EnumSet<E extends Enum<E>> extends AbstractSet<E> implements Cloneable, java.io.Serializable
{
    public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
        if (universe.length <= 64)
            return new RegularEnumSet<>(elementType, universe);
        else
            return new JumboEnumSet<>(elementType, universe);
    }
}
```

5. 정적 팩터리 메서드를 작성하는 시점에는 반환할 객체의 클래스가 존재하지 않아도 된다
> 이런 유연함은 서비스 제공자 프레임워크를 만드는 근간이 됨 (ex. JDBC)
> provider는 서비스의 구현체이고, 이런 구현체를 클라이언트에 제공하는 역활을 프레임워크가 통제하여, 클라이언트를 구현체로 부터 분리
> service provider framework는 3개의 핵심 컴포넌트로 이루어짐 [참고 URL](https://eyevsky.tistory.com/entry/Service-Provider-Framework-Pattern)
  - service interface : 구현체의 동작을 정의
  - provider registration API : 제공자가 구현체를 등록할때 사용
  - service access API : 클라이언트가 서비스의 인스턴스를 얻을 때 사용
  - 

### item 2. 생성자에 매개변수가 많다면 빌더를 고려하라

- 매개변수가 많은 생성자의 경우 개발자들은 주로 점층적 생성자 패턴을 사용
> 점층척 생성자 패턴이란? 매개변수의 경우의 수만큼 생성자를 만듬

> 단점: 매개변수가 늘어날 수록 클라이언트 코드 작성이나 읽기가 어려워짐
```java
public class NutritionFact {
	private final int servingSize;
	private final int servings;
	private final int calories;
	private final int fat;
	private final int sodium;
	private final int carbohydrate;

	public NutritionFact(int servingSize, int servings) {
		this.servingSize = servingSize;
		this.servings = servings;
	}

	public NutritionFact(int servingSize, int servings, int calories) {
		this.servingSize = servingSize;
		this.servings = servings;
		this.calories = calories;
	}

	public NutritionFact(int servingSize, int servings, int calories, int fat) {
		this.servingSize = servingSize;
		this.servings = servings;
		this.calories = calories;
		this.fat = fat;
	}

	public NutritionFact(int servingSize, int servings, int calories, int fat, int sodium) {
		this.servingSize = servingSize;
		this.servings = servings;
		this.calories = calories;
		this.fat = fat;
		this.sodium = sodium;
	}

	public NutritionFact(int servingSize, int servings, int calories, int fat, int sodium, int carbohydrate) {
		this.servingSize = servingSize;
		this.servings = servings;
		this.calories = calories;
		this.fat = fat;
		this.sodium = sodium;
		this.carbohydrate = carbohydrate;
	}

	public static void main(String[] args) {
		NutritionFact cocaCola = new NutritionFact(240, 8, 100, 0, 35, 27);

	}
}
```

- 자바빈즈 패턴 사용
> 자바빈즈 패턴 이란? 매개변수 없는 생성자 + setter 메소드 사용

> 단점: 객체 하나를 만들기 위해 메소드를 여러개 호출해야 하고, 객체가 완전히 생성되기 전까지 일관성이 무너진 상태, 클래스를 불변으로 만들 수 없다
```java
public class NutritionFactsBeansPattern {
	private int servingSize = -1;
	private int servings = -1;
	private int calories = 0;
	private int fat = 0;
	private int sodium = 0;
	private int carbohydrate = 0;

	public NutritionFactsBeansPattern() {
	}

	public void setServingSize(int servingSize) {
		this.servingSize = servingSize;
	}

	public void setServings(int servings) {
		this.servings = servings;
	}

	public void setCalories(int calories) {
		this.calories = calories;
	}

	public void setFat(int fat) {
		this.fat = fat;
	}

	public void setSodium(int sodium) {
		this.sodium = sodium;
	}

	public void setCarbohydrate(int carbohydrate) {
		this.carbohydrate = carbohydrate;
	}

	public static void main(String[] args) {
		NutritionFactsBeansPattern cocaCola = new NutritionFactsBeansPattern();
		
		cocaCola.setServingSize(240);
		cocaCola.setServings(8);
		cocaCola.setCalories(100);
		cocaCola.setSodium(35);
		cocaCola.setCarbohydrate(27);
	}
}
```

- 빌더 패턴 사용
> 빌더 패턴 이란? 생성할 클래스 안에 정적 멤버 클래스를 만들어 일종의 세터 메서드를 통해 원하는 선택 매개변수들을 설정
```java
public class NutritionFactsBuilderPattern {

	private final int servingSize;
	private final int servings;

	private int calories = 0;
	private int fat = 0;
	private int sodium = 0;
	private int carbohydrate = 0;

	public NutritionFactsBuilderPattern(Builder builder) {
		servingSize = builder.servingSize;
		servings = builder.servings;
		calories = builder.calories;
		fat = builder.fat;
		sodium = builder.sodium;
		carbohydrate = builder.carbohydrate;
	}

	public static class Builder {
		private final int servingSize;
		private final int servings;

		private int calories = 0;
		private int fat = 0;
		private int sodium = 0;
		private int carbohydrate = 0;

		public Builder(int servingSize, int servings) {
			this.servingSize = servingSize;
			this.servings = servings;
		}

		public Builder calories(int val) {
			calories = val;
			return this;
		}

		public Builder fat(int val) {
			fat = val;
			return this;
		}

		public Builder sodium(int val) {
			sodium = val;
			return this;
		}

		public Builder carbohydrate(int val) {
			carbohydrate = val;
			return this;
		}

		public NutritionFactsBuilderPattern build() {
			return new NutritionFactsBuilderPattern(this);
		}

	}

	public static void main(String[] args) {
		NutritionFactsBuilderPattern cocaCola = new Builder(240, 8).calories(100)
			.sodium(35)
			.carbohydrate(27)
			.build();
	}
}
```



