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

> 장점1 : 점층적 생성자 패턴의 안정성과 자바 빈즈 패턴의 가돋성을 겸비, 클래스 불변 가능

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
> 장점2 : 계층적으로 설계된 클래스와함께 쓰기 좋다




