# Python 프로그래밍 및 데이터 처리 기초

## Day 9. Python 함수

### 오늘 배운 내용
- 함수: `def`로 정의하고 이름으로 호출
- 매개변수와 인수: 함수에 값 전달하기
- 결과 돌려주기: `return`, `print()`와의 차이
- 인수 활용: 기본값, 키워드 인수, `*args`, `**kwargs`
- 함수 설명: 타입 힌트, Docstring
- 변수의 범위: 지역 변수, 전역 변수, LEGB 규칙
- lambda 함수: `sorted()`, `min()`, `map()`, `filter()`와 함께 사용

<br>

### 핵심 개념
- **함수(Function)**: 자주 쓰는 코드를 하나로 묶어 이름을 붙인 것
  - 정의: `def 함수이름(매개변수):`, 등록만 되고 실행되지는 않음
  - 호출: `함수이름()`, 괄호가 있어야 실행되고 정의한 뒤에 호출해야 함
  - 이름 짓기: 어떤 일을 하는지 알 수 있게 동사로 시작 (`calculate_bmi`)
  - `pass`: 아직 내용을 정하지 못했을 때 자리를 채우는 코드

<br>

  - **매개변수(Parameter)**: 함수를 만들 때 괄호 안에 쓰는 변수 이름
  - **인수(Argument)**: 함수를 부를 때 넣는 실제 값, 작성한 순서대로 전달됨

<br>

- **return**: 함수의 결과를 호출한 곳으로 돌려주는 명령어
  - `print()`와의 차이: `print()`는 화면에 보여 주기만 하고, `return`은 값을 저장하거나 계산에 쓸 수 있음
  - `return`이 없는 함수: `None`을 돌려줌
  - 실행 종료: `return`을 만나면 함수의 나머지 코드는 실행하지 않음
  - 여러 값 돌려주기: `return a, b`는 튜플로 돌려주므로 언패킹해서 받음

<br>

- **인수를 전달하는 방법**
  - 기본값: 인수를 생략하면 자동으로 쓰이는 값, 기본값이 있는 매개변수는 뒤쪽에 작성
  - 키워드 인수: `이름=값`으로 전달, 순서가 바뀌어도 됨
  - `*args`: 인수를 개수 제한 없이 받아 튜플로 모음
  - `**kwargs`: `이름=값` 인수를 개수 제한 없이 받아 딕셔너리로 모음

<br>

- **함수를 설명하는 방법**
  - 타입 힌트: 매개변수와 반환값의 자료형을 적어 두는 표시 (`def bmi(weight: float) -> float:`)
  - 타입 힌트 주의할 점: 설명일 뿐이라 다른 자료형을 넣어도 막지 않음
  - Docstring: 함수 바로 아래 `"""설명"""`으로 쓰는 설명서, `help(함수이름)`으로 확인

<br>

- **변수의 범위**
  - 지역 변수: 함수 안에서 만든 변수, 함수 밖에서 사용 불가
  - 전역 변수: 함수 밖에서 만든 변수, 함수 안에서 읽기 가능
  - **LEGB 규칙: 변수를 지역(L) → 감싸는 함수(E) → 전역(G) → 내장(B) 순서로 찾음**
  - 주의할 점: `max`, `list`, `sum` 같은 내장 함수 이름은 변수 이름으로 쓰지 않기

<br>

- **lambda 함수**: `def` 없이 한 줄로 만드는 간단한 함수
  - 형태: `lambda 매개변수: 돌려줄 값`, `return`은 쓰지 않음
  - 용도: 다른 함수에 잠깐 쓸 함수를 넘겨줄 때 사용
  - `sorted()` / `max()` / `min()`: `key=lambda`로 정렬하거나 고르는 기준 정하기
  - `map(함수, 목록)`: 모든 값에 함수 적용
  - `filter(함수, 목록)`: 조건에 맞는 값만 골라내기
  - 주의할 점: `map()`, `filter()`의 결과를 보려면 `list()`로 감싸기

<br>

### 실습 내용

#### print와 return 비교하기
- `return`: 결과를 돌려주어 변수에 저장
```python
def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

result1 = add_print(1, 1)                    # 2가 출력되지만 result1은 None
result2 = add_return(2, 2)                   # result2는 4
```

<br>

#### 기본값과 키워드 인수 사용하기
- `ml=200`: 값을 넣지 않으면 200 사용
```python
def total_water(cups, ml=200):
    return cups * ml

total_water(8)                               # 1600, 기본값 사용
total_water(ml=500, cups=3)                  # 1500, 순서가 바뀌어도 됨
```

<br>

#### 정상 범위를 벗어난 검사 찾기
- `**results`: 검사 이름과 결과를 딕셔너리로 받기
- `items()`: 키와 값을 함께 꺼내기
```python
CBC = {"WBC": (4.0, 10.0), "Hb": (12.0, 16.0), "PLT": (150, 400)}

def find_abnormal(**results):
    abnormal = []
    for key, value in results.items():
        low, high = CBC[key]                 # 정상 범위 꺼내기
        if not low <= value <= high:         # 범위를 벗어나면
            abnormal.append(key)
    return abnormal

find_abnormal(WBC=12.3, Hb=13.0, PLT=120)    # ['WBC', 'PLT']
```
<br>

#### 함수 조합하기
- 함수 안에서 다른 함수를 불러와 사용
```python
def bmi(weight, height):
    return weight / height ** 2

def classify_bmi(value):
    return "비만" if value >= 25 else "비만 아님"

def bmi_report(name, weight, height):
    value = bmi(weight, height)              # 계산
    text = classify_bmi(value)               # 분류
    return f"{name}: {value:.1f} {text}"

bmi_report("김철수", 82, 1.75)               # 김철수: 26.8 비만
```

<br>

#### lambda로 환자 정렬하고 골라내기
- `sorted(목록, key=함수)`: 기준을 정해 정렬
- `filter(함수, 목록)`: 조건에 맞는 환자만 고르기
```python
patients = [{"name": "김철수", "pain": 7}, {"name": "이영희", "pain": 3}]

by_risk = sorted(patients, key=lambda p: p["pain"], reverse=True)    # 통증 높은 순
rrt = list(filter(lambda p: p["pain"] >= 5, patients))               # 통증 5점 이상
```

<br>

#### ⭐
- `return`: 값을 돌려주고 함수 종료, 없으면 `None` (`print()`는 화면에 보여 주기만 함)
- `def f(a, b=200)`: 기본값이 있는 매개변수는 뒤쪽에 작성
- `*args` / `**kwargs`: 여러 인수를 튜플로 / 딕셔너리로 받기
- LEGB 규칙: 변수를 지역 → 감싸는 함수 → 전역 → 내장 순서로 찾음
- `lambda 매개변수: 돌려줄 값`: 이름 없이 한 줄로 만드는 함수, `return`은 쓰지 않음

<br>

---

### 새롭게 알게 된 점
타입 힌트로 함수의 매개변수와 반환값이 어떤 자료형인지 표시할 수 있다는 것을 알게 됨

<br>

### 어려웠던 점
함수 안에서 다른 함수를 불러와 조합할 때, 값이 어떤 순서로 전달되는지 헷갈렸음