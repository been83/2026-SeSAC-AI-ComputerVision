# Python 프로그래밍 및 데이터 처리 기초

## Day 08. Python 반복문

### 오늘 배운 내용
- while문: 조건이 참인 동안 반복, 무한 루프
- 반복 제어: `break`, `continue`
- for문: 목록에서 값을 하나씩 꺼내며 반복
- 누적 패턴: 합계, 개수, 최댓값, 빈 리스트에 모으기
- 반복에 쓰는 함수: `range()`, `enumerate()`, `zip()`
- 중첩 for문: 반복문 안에서 반복하기
- 컴프리헨션: 리스트, 집합, 딕셔너리를 한 줄로 만들기
<br>

### 핵심 개념

- **while문**: 조건이 참인 동안 코드를 반복하는 반복문
  - 3요소: 시작값(`n = 1`), 조건(`while n <= 5:`), 변화(`n += 1`)
  - 무한 루프: 조건이 거짓이 되지 않아 끝나지 않는 반복, 변화 코드를 빠뜨리면 발생
  - 정지 방법: Colab은 ■ 버튼, 터미널은 Ctrl + C
  - `while True`: 일부러 쓰는 무한 루프, 원하는 조건이 되면 `break`로 종료
- **break와 continue**
  - `break`: 반복문을 즉시 끝냄
  - `continue`: 아래 코드를 건너뛰고 다음 반복으로 넘어감
  - 주의할 점: while문에서는 `i += 1`을 `continue`보다 위에 작성, 아래에 쓰면 무한 루프

<br>

- **for문**: 목록에서 값을 하나씩 꺼내 반복하는 반복문
  - 장점: 시작값과 변화 코드가 필요 없고, 무한 루프 걱정이 거의 없음
  - 이름 짓기: 목록은 복수형(`temps`), 꺼낸 값은 단수형(`temp`)

<br>

- **이터러블(Iterable)**: 값을 하나씩 꺼낼 수 있어 for문에 넣을 수 있는 객체
  - 가능: 리스트, 튜플, 문자열(한 글자씩), 딕셔너리(키), 집합, `range()`
  - 불가능: 숫자, 불리언 (`for i in 5` → `TypeError`)

<br>

- **누적 패턴**: 시작값을 정해 두고 반복하면서 결과를 모으는 방법
  - 합계: 0에서 시작해 값을 더함 (`total += v`)
  - 개수: 0에서 시작해 조건에 맞으면 1씩 더함 (`count += 1`)
  - 최댓값: 첫 값에서 시작해 더 큰 값이 나오면 바꿈
  - 모으기: 빈 리스트에서 시작해 `append()`로 추가, 빈 리스트는 for문 위에 작성

<br>

- **반복에 쓰는 함수**
  - `range(시작, 끝, 간격)`: 연속된 숫자 만들기, 끝 번호는 포함하지 않음
  - `enumerate(목록)`: 번호와 값을 함께 꺼내기, `start=1`을 쓰면 1번부터
  - `zip(목록1, 목록2)`: 같은 위치의 값끼리 짝지어 꺼내기

<br>

- **중첩 for문**: for문 안에 for문을 넣은 것
  - 실행 순서: 바깥이 한 번 도는 동안 안쪽은 처음부터 끝까지 반복
  - 전체 반복 횟수: 바깥 횟수 × 안쪽 횟수

<br>

- **컴프리헨션(Comprehension)**: for문으로 자료형을 만드는 과정을 한 줄로 줄여 쓰는 방법
  - 리스트: `[식 for x in a]`
  - 조건 추가: `[식 for x in a if 조건]`, 조건에 맞는 값만 담음
  - 집합: `{식 for x in a}`, 중복 자동 제거
  - 딕셔너리: `{키: 값 for x in a}`
  - 주의할 점: 한 줄이 너무 길고 복잡해지면 일반 for문이 더 읽기 쉬움

<br>

- **제너레이터(Generator)**: 값을 필요할 때마다 하나씩 만들어 주는 기능
  - `(식 for x in a)`: 튜플이 아니라 제너레이터 생성
  - 특징: 메모리 절약, 한 번 꺼낸 값은 다시 꺼낼 수 없음

<br>

- **for문과 while문 비교**

| 구분 | for문 | while문 |
|---|---|---|
| 사용할 때 | 반복 횟수나 대상이 정해져 있을 때 | 언제 끝날지 모를 때 |
| 예시 | 환자 명단 전체 확인 | 올바른 값이 입력될 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 |

<br>

### 실습 내용

#### 처음 나온 위험 수치 찾기
- `break`: 찾으면 반복 종료
```python
while i < len(k_values):
    if k_values[i] >= 6.0:
        break
    i += 1
```

<br>

#### 측정불가 건너뛰고 평균 구하기
- `continue`: 아래 코드를 건너뛰고 다음 반복으로
```python
while i < len(glucose_log):
    glucose = glucose_log[i]
    i += 1                                   # continue보다 위에 작성
    if glucose == "측정불가":
        continue
    total += glucose
    count += 1                               # 유효한 측정만 세기
```

<br>

#### 올바른 값이 입력될 때까지 다시 묻기
- `while True`: `break`를 만날 때까지 계속 반복
```python
while True:
    hr = int(input("맥박을 입력해주세요 (30 ~ 250)"))
    if 30 <= hr <= 250:
        break
    print("잘못된 값입니다. 다시 입력하세요.")
```

<br>

#### 누적 패턴
- 합계: 0에서 시작해 값을 더함
- 개수: 0에서 시작해 조건에 맞으면 1씩 더함
- 모으기: 빈 리스트에서 시작해 `append()`로 추가
```python
total_intake = 0
for intake in intakes:
    total_intake += intake                   # 합계

abnormal = 0
for cr in creatinine:
    if cr > 1.2:
        abnormal += 1                        # 개수

pulse_pressures = []
for sbp, dbp in bp_records:
    pulse_pressures.append(sbp - dbp)        # 모으기
```

<br>

#### range, enumerate, zip 사용하기
- `range(시작, 끝, 간격)`: 연속된 숫자 만들기
- `enumerate(목록, start=1)`: 1번부터 번호 붙이기
- `zip(목록1, 목록2)`: 같은 위치끼리 짝짓기
```python
for hour in range(0, 24, 4):                 # 0시부터 4시간마다
    check_times.append(f"{hour}시")

for i, name in enumerate(waiting, start=1):
    board.append(f"{i}번: {name}")

for name, temp in zip(names, temps):
    if temp >= 38.0:
        fever_patients.append(name)
```

<br>

#### 리스트 컴프리헨션으로 바꾸기
- `[식 for x in a]`: 모든 값 변환
- `[x for x in a if 조건]`: 조건에 맞는 값만 담기
```python
clean = [s.strip().upper() for s in raw]     # 공백 제거 + 대문자
hypertensive = [sbp for sbp in sbp_list if sbp >= 140]
```

<br>

#### 종합 실습: 일주일 걸음 수 건강 리포트
- `zip()`: 요일과 걸음 수 짝짓기
- `if-elif-else`: 걸음 수에 따라 상태 정하기
```python
for day, step in zip(days, steps):
    total += step
    if step >= 8000:
        status = "목표 달성"
        good_days.append(day)                # 달성한 요일 모으기
    elif step >= 5000:
        status = "조금 부족"
    else:
        status = "운동 필요"
```
<br>

#### ⭐
- `break`: 반복을 끝냄 
- `continue`: 이번 차례만 건너뜀
- `for`: 횟수나 대상이 정해져 있을 때
- `while`: 언제 끝날지 모를 때
- `range(1, 8)`: 1부터 7까지, 끝 번호는 포함하지 않음
- `enumerate()`: 번호와 값을 함께 
- `zip()`: 여러 목록을 짝지어 꺼내기

<br>

### 🎯 Computer Vision 미리보기

#### 영상의 픽셀 하나씩 꺼내기
- 흑백 영상: 픽셀 밝기를 담은 중첩 리스트
- 중첩 for문: 바깥은 행, 안쪽은 그 행의 픽셀을 꺼냄
```python
total = 0
for row in image:                            # 행을 하나씩
    for pixel in row:                        # 픽셀을 하나씩
        total += pixel                       # 밝기 합계
```

<br>

#### 영상 파일만 골라내기
- `endswith(".dcm")`: 파일 이름이 `.dcm`으로 끝나는지 확인
- 용도: 폴더에 섞여 있는 파일 중 영상만 고를 때 자주 사용
```python
images = [f for f in files if f.endswith(".png") or f.endswith(".dcm")]
```

<br>

#### 픽셀 값 정규화하기
- 정규화(Normalization): 픽셀값을 일정한 범위로 변환하는 것
- 255로 나누는 이유: 8비트 흑백 영상의 밝기 `0~255`를 `0~1`로 바꾸기 위함
- 변환 결과: 0은 0.0(검정), 128은 약 0.5(중간 밝기), 255는 1.0(흰색)
```python
normalized = [round(p / 255, 2) for p in row]
```

<br>

---

### 새롭게 알게 된 점
`zip()`을 쓰면 여러 리스트의 값을 같은 위치끼리 짝지어 한 번에 꺼낼 수 있다는 것을 알게 됨

<br>

### 어려웠던 점
컴프리헨션이 익숙하지 않아서 코드 작성이 어려웠음