# Python 프로그래밍 및 데이터 처리 기초

## Day 10. Python 객체지향 프로그래밍 I

### 오늘 배운 내용
- 객체: 데이터(속성)와 기능(메서드)을 함께 가진 대상
- 클래스: 객체를 만드는 설계도, `class`로 정의
- 생성자: 객체를 만들 때 자동으로 실행되는 `__init__`
- self: 메서드를 실행하는 객체 자신
- 속성의 종류: 클래스 속성, 인스턴스 속성
- 메서드의 종류: 인스턴스 메서드, 클래스 메서드, 정적 메서드

<br>

### 핵심 개념

- **데코레이터(Decorator)**: 원래 함수는 그대로 두고, 앞뒤에 기능을 덧붙여 주는 함수 → 🎁 선물 포장지
  - 원리: 함수를 받아서 기능을 덧붙인 새 함수를 돌려줌
  - 사용법: 함수 위에 `@데코레이터이름` 작성, `@timer`는 `greet = timer(greet)`와 같은 의미
  - 장점: 원래 코드를 고치지 않고, 여러 함수에 같은 기능을 한 줄로 추가 (예: 실행 시간 재기)
  - 주의할 점: 직접 만든 `@timer`는 괄호 없이 작성, `@timer()`로 쓰면 에러 발생
  - 자주 보는 예: `@classmethod`, `@staticmethod`, `@property`

<br>

#### 객체지향 프로그램

- **클래스(Class)**: 객체를 만들기 위한 설계도 → 📝 빈 등록 양식
  - 정의: `class 클래스이름:`, 이름은 PascalCase로 작성 (`AnimalManager`)
  - 필요한 이유: 데이터와 기능을 하나로 묶어 관리, `eat(dog1)` 대신 `dog1.eat()`으로 사용
- **객체(Object)**: 클래스로 만든 실제 대상 → 🐶 채워진 등록 양식
  - 생성: `dog1 = Animal()`, 클래스 하나로 여러 개를 만들 수 있음
  - 독립성: `dog1`의 나이를 바꿔도 `cat1`의 나이는 그대로
  - 인스턴스(Instance): 객체와 같은 말, 어느 클래스에서 만들어졌는지 강조할 때 사용
- **속성(Attribute)**: 객체가 가진 데이터, 괄호 없이 사용 (`dog1.age`)
- **메서드(Method)**: 클래스 안에 정의한 함수, 괄호를 붙여 사용 (`dog1.human_age()`)
- **생성자 `__init__`**: 객체를 만들 때 속성의 초기값을 정하는 메서드
  - 실행: 객체를 만들 때마다 자동으로 한 번 실행, 직접 부르지 않음
  - 인수 전달: 필수 매개변수에 맞는 값을 넣지 않으면 `TypeError`
  - 기본값: 함수처럼 지정 가능 (`age=1`)
  - 주의할 점: 앞뒤로 밑줄 2개씩, `return`으로 값을 돌려주지 않음

<br>

- **self**: 메서드를 실행하는 현재 객체 자신
  - 위치: 인스턴스 메서드의 첫 번째 매개변수, 호출할 때는 자동으로 전달되므로 생략
  - 속성 사용: `self.name`으로 객체의 데이터를 저장하거나 가져옴
  - 메서드 사용: `self.bmi()`로 같은 객체의 다른 메서드 호출
  - 주의할 점: `name = name`처럼 `self.`을 빠뜨리면 객체에 저장되지 않음

<br>

- **속성의 종류**

| 구분 | 클래스 속성 | 인스턴스 속성 |
|---|---|---|
| 만드는 위치 | 클래스 안, 메서드 바깥 | 주로 `__init__` 안 |
| 만드는 방법 | `clinic = "새싹 동물병원"` | `self.name = name` |
| 저장 | 모든 객체가 공유 | 객체마다 따로 |
| 용도 | 공통인 값, 전체 개수 세기 | 객체마다 다른 값 |

<br>

- **메서드의 종류**

| 구분 | 인스턴스 메서드 | 클래스 메서드 | 정적 메서드 |
|---|---|---|---|
| 표시 | 없음 | `@classmethod` | `@staticmethod` |
| 첫 번째 매개변수 | `self` | `cls` | 없음 |
| 용도 | 객체의 데이터를 쓸 때 | 클래스 전체와 관련된 일 | 객체 데이터가 필요 없는 기능 |
| 호출 | `dog1.human_age()` | `Animal.total_count()` | `Animal.is_valid_age(5)` |

<br>

### 실습 내용

#### 생성자로 객체 만들기
- `__init__`: 객체를 만들 때 이름과 나이 저장
```python
class Animal:
    def __init__(self, name, age=1):
        self.name = name                     # 객체에 저장
        self.age = age

dog1 = Animal("초코")                        # age는 기본값 1
cat1 = Animal("나비", age=5)

print(dog1.name, dog1.age)                   # 초코 1
print(cat1.name, cat1.age)                   # 나비 5
```

<br>

#### 클래스 속성 공유하기
- `Animal.count`: 모든 객체가 공유하는 값으로 전체 개수 세기
- `Animal.clinic = 값`: 모든 객체에 반영
- `dog1.clinic = 값`: 그 객체에만 적용
```python
class Animal:
    clinic = "새싹 동물병원"
    count = 0

    def __init__(self, name):
        self.name = name
        Animal.count += 1                    # 객체를 만들 때마다 1 증가

dog1 = Animal("초코")
cat1 = Animal("나비")
print(Animal.count)                          # 2

Animal.clinic = "새싹 24시 동물병원"         # 모든 객체에 반영
dog1.clinic = "행복 동물병원"                # dog1에만 적용
print(dog1.clinic)                           # 행복 동물병원
print(cat1.clinic)                           # 새싹 24시 동물병원
```

<br>

#### 세 가지 메서드 만들기
- `@classmethod` / `@staticmethod`: 클래스 메서드 / 정적 메서드 표시
- `isinstance(값, 자료형)`: 값이 그 자료형인지 확인
```python
class Animal:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    def human_age(self):                     # 인스턴스 메서드
        return self.age * 7

    @classmethod
    def total_count(cls):                    # 클래스 메서드
        return cls.count

    @staticmethod
    def is_valid_age(age):                   # 정적 메서드
        return isinstance(age, int) and 0 <= age <= 30

dog1 = Animal("초코", 3)
print(dog1.human_age())                      # 21
print(Animal.total_count())                  # 1
print(Animal.is_valid_age("세살"))           # False
```

<br>

#### 종합 실습: 환자 클래스 만들기
- `self.bmi()`: 같은 객체의 다른 메서드 불러오기
```python
class Patient:
    count = 0

    def __init__(self, name, age, height_cm, weight_kg):
        self.name = name
        self.age = age
        self.height_cm = height_cm
        self.weight_kg = weight_kg
        Patient.count += 1

    def bmi(self):
        height_m = self.height_cm / 100      # cm를 m로 바꾸기
        return round(self.weight_kg / height_m ** 2, 1)

    def summary(self):
        return f"{self.name} ({self.age}세) BMI {self.bmi()}"

minjun = Patient("김민준", 45, 175, 82)
print(minjun.summary())                      # 김민준 (45세) BMI 26.8
```


<br>

#### ⭐
- 클래스 / 객체: 설계도 / 설계도로 만든 실제 대상
- `__init__`: 객체를 만들 때 자동으로 실행, 속성의 초기값 설정
- `self.name = name`: 객체에 값 저장, `self.`을 빠뜨리면 저장되지 않음
- 클래스 속성 / 인스턴스 속성: 모든 객체가 공유 / 객체마다 따로
- `self` / `cls`: 객체 자신 / 클래스 자신

<br>

---

### 새롭게 알게 된 점
`@`가 붙은 데코레이터를 사용하면 원래 함수를 고치지 않고 기능을 덧붙일 수 있다는 것을 알게 됨

<br>

### 어려웠던 점
인스턴스 메서드, 클래스 메서드, 정적 메서드를 언제 써야 하는지 헷갈렸음