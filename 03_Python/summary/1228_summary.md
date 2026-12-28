# Python 프로그래밍 및 데이터 처리 기초

## Day 07. Python 조건문

### 오늘 배운 내용
- Boolean: `True`, `False`와 비교 연산자
- 논리 연산자: `and`, `or`, `not`
- 참과 거짓: Truthy와 Falsy, `bool()`로 확인
- 객체 복사: `copy()`, `copy.deepcopy()`
- 조건문: `if`, `elif`, `else`
- 조건문 활용: 중첩 if, `in`, `not in`, 한 줄 if
<br>

### 핵심 개념
#### 자료형
- **Boolean**: `True`(참)와 `False`(거짓) 두 값만 가지는 자료형, 첫 글자는 반드시 대문자

<br>

- **비교 연산자**: `==`, `!=`, `>`, `<`, `>=`, `<=`, 결과는 항상 `True` 또는 `False`
  - 범위 비교: `4.0 <= wbc <= 10.0`처럼 한 줄로 작성 가능
  - 숫자처럼 계산: `True`는 1, `False`는 0, 만족한 기준의 개수를 셀 때 유용
- **논리 연산자**: 여러 조건을 조합하는 연산자
  - `and`: 둘 다 참일 때 참
  - `or`: 하나라도 참이면 참
  - `not`: 참과 거짓을 뒤집음
  - 계산 순서: 괄호 → 비교 연산자 → `not` → `and` → `or`
- **Truthy와 Falsy**: 조건 자리에서 참 / 거짓으로 판단되는 값
  - Falsy: `0`, `0.0`, `""`, `[]`, `()`, `{}`, `set()`, `None`
  - Truthy: 그 밖의 모든 값, `" "`(공백), `"False"`(문자열), `[0]`도 참

<br>

- **객체 복사**: 가변 객체의 원본을 지키면서 수정할 때 사용
  - `b = a`: 복사가 아니라 같은 객체에 이름표를 하나 더 붙인 것, `b`를 바꾸면 `a`도 바뀜
  - 얕은 복사 `a.copy()`: 바깥 그릇만 새로 만듦, 한 겹짜리 데이터에 사용
  - 깊은 복사 `copy.deepcopy(a)`: 안쪽 리스트까지 모두 새로 만듦, 중첩 리스트에 사용

<br>

#### 제어문
- **제어문**: 상황에 따라 코드를 골라 실행하거나 반복하게 하는 문법 (조건문 `if`, 반복문 `while`, `for`)
- **if문**: 조건이 참일 때만 코드를 실행하는 조건문
  - 작성 규칙: 조건 뒤에 콜론(`:`), 실행할 코드는 스페이스 4칸 들여쓰기
  - 들여쓰기: 들여쓴 줄만 `if`에 소속, 들여쓰지 않은 줄은 조건과 상관없이 실행
  - `if-else`: 두 갈래로 나누기, `else` 뒤에는 조건을 쓰지 않음
  - `if-elif-else`: 여러 갈래로 나누기, 처음으로 참인 하나만 실행하고 끝남
  - 조건의 순서: 위에서부터 확인하므로 `>=`는 높은 기준부터, `<`는 낮은 기준부터 작성

<br>

- **조건문 활용**
  - 중첩 if: `if` 안에 `if`를 넣어 추가 조건 확인, 깊어지면 `and`로 합치기
  - `in` / `not in`: 목록에 들어 있는지 / 없는지로 판단
  - 한 줄 if: `값1 if 조건 else 값2`, 참이면 값1, 거짓이면 값2
  - 기준값(threshold): AI가 예측한 확률을 어디서부터 의심으로 볼지 정하는 값



### 실습 내용
#### 환자 상태 판단하기
- `>=` / `<`: 이상 / 미만인지 비교
- `최솟값 <= 값 <= 최댓값`: 정상 범위 안에 있는지 확인
```python
has_fever = temp >= 38.0
is_hypotensive = sbp < 90
wbc_normal = 4.0 <= wbc <= 10.0
```

<br>

#### SIRS 기준 개수 세기
- `or`: 하나라도 참이면 참
- `True` + `True`: 1 + 1로 계산
```python
c1 = temp > 38.0 or temp < 36.0
c4 = wbc > 12.0 or wbc < 4.0
sirs_count = c1 + c2 + c3 + c4               # 만족한 기준의 개수
```

<br>

#### 원본 지키면서 복사하기
- `copy()`: 새 리스트를 만들어 복사
```python
work_row = original_row.copy()
work_row[0] = 0                              # 원본은 그대로
```

<br>

#### 비어 있는지 확인하기
- `if 변수`: 값이 들어 있으면 실행
- `if not 변수`: 비어 있으면 실행
```python
if pending_tests:
    print("남은 검사:", pending_tests)

if not doctor_note:
    print("의사 메모 없음")
```

<br>

#### BMI 분류하기
- `if` / `elif` / `else`: 높은 기준부터 차례로 확인
```python
if bmi >= 25:
    bmi_message = "비만"
elif bmi >= 23:
    bmi_message = "비만 전 단계"
elif bmi >= 18.5:
    bmi_message = "정상"
else:
    bmi_message = "저체중"
```

<br>

#### 처방 가능 여부 확인하기
- `값 in 리스트`: 리스트에 들어 있는지 확인
```python
if order in allergies:
    decision = "처방 금지"
else:
    decision = "처방 가능"
```

<br>

#### AI 예측 결과 판정하기
- `값1 if 조건 else 값2`: 간단한 if-else를 한 줄로 쓰기
```python
result = "암 의심" if cancer_prob >= 0.5 else "암 가능성 낮음"
```

<br>

#### 종합 실습: 응급실 환자 분류
- `not` / `or` / `in`: 여러 조건을 조합해 위급한 등급부터 확인
- `딕셔너리[키]`: 환자 정보와 등급별 목표 진료 시간 꺼내기
```python
if not patients["conscious"] or patients["spo2"] < 85:
    level = 1
elif patients["complaint"] in red_flags or patients["sbp"] < 90:
    level = 2
elif patients["temp"] >= 39.0 or patients["hr"] > 120:
    level = 3
elif patients["pain"] >= 4:
    level = 4
else:
    level = 5

wait = target_minutes[level]
```

<br>

#### ⭐
- `=` / `==`: 값 넣기 / 같은지 비교
- `>=` / `>`: 이상(그 값 포함) / 초과(그 값 제외)
- `딕셔너리[키]`: 키로 값 꺼내기 (`patients["temp"]`)
- `if` 여러 개 / `if-elif`: 각각 따로 확인 / 처음 참인 하나만 실행
- `elif` 순서: 높은 기준부터 작성, 순서가 바뀌면 결과도 달라짐
- `변수 == "a" or "b"`: 항상 참이 되는 실수, `변수 in ["a", "b"]`로 작성
- `[]` / `[0]`: 비어 있어서 거짓 / 값이 있어서 참

<br>

---

### 새롭게 알게 된 점
`True`는 1, `False`는 0으로 계산되어, 조건을 만족한 개수를 셀 수 있다는 것을 알게 됨

<br>

### 어려웠던 점
이상, 초과, 이하, 미만을 비교 연산자로 바꾸는 것이 헷갈렸고, 딕셔너리에서 키로 값을 꺼내는 방법이 잘 떠오르지 않았음

- 이상 / 이하: 그 값을 포함하므로 =가 붙음 → >= / <=
- 초과 / 미만: 그 값을 포함하지 않으므로 =가 없음 → > / <
- 딕셔너리: 리스트의 번호 자리에 키를 넣기 → patients["temp"]는 39.4