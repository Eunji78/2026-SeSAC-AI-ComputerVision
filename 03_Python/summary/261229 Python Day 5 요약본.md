# Python Day 5 요약: 반복문

2026년 12월 29일

## 한눈에 보기

반복할 대상이나 횟수가 정해져 있으면 `for`, 언제 끝날지 모르면 `while`을 씁니다.

| 구분 | for | while |
| --- | --- | --- |
| 언제 쓰나 | 대상·횟수가 정해져 있을 때 | 조건을 만족할 때까지 |
| 예 | 환자 명단 전체 확인, 10회 반복 | 올바른 값이 입력될 때까지 |
| 무한 루프 위험 | 거의 없음 | 있음 (변화 코드를 빠뜨리면) |

| 문법 | 핵심 |
| --- | --- |
| `break` | 반복문을 즉시 종료 |
| `continue` | 이번 회차만 건너뛰고 다음으로 |
| `range(시작, 끝, 간격)` | 연속된 숫자, 끝은 미포함 |
| `enumerate(a, start=1)` | 번호와 값을 함께 꺼냄 |
| `zip(a, b)` | 같은 위치끼리 짝지어 꺼냄 |
| `[식 for x in a if 조건]` | 변환과 골라내기를 한 줄로 |

## while문

while문은 조건이 참인 동안 반복하며, **시작값·조건·변화** 3요소가 필요합니다. 변화가 없으면 무한 루프에 빠집니다. 멈추려면 Colab은 ■ 버튼, 터미널은 `Ctrl + C`를 누릅니다.

### 기초 (실습 5-1)

```python
# (1) 1부터 5까지 출력
n = 1             # 시작값
while n <= 5:     # 조건
    print(n)
    n += 1        # 변화

# (2) 1부터 10까지 더하기
total = 0
n = 1
while n <= 10:
    total += n
    n += 1
print(total)      # 55

# (3) 간식 5개를 하나씩 먹으며 남은 개수 세기
snacks = 5
count = 0
while snacks > 0:
    snacks -= 1
    count += 1
    print(f"{count}개 먹음, 남은 간식{snacks}개")

# (4) 로켓 발사 카운트다운: 값을 줄여 가는 반복
n = 10
while n >= 0:
    print(n)
    n -= 1
print("발사")
```

### break: 즉시 멈추기 (실습 5-2)

`break`를 만나면 조건과 상관없이 반복문을 빠져나옵니다.

```python
# 처음으로 위험 수치(6.0 이상)가 나온 순서 찾기
k_values = [4.2, 4.8, 5.3, 6.2, 6.5, 5.9]
i = 0
while i < len(k_values):
    if k_values[i] >= 6.0:
        break
    i += 1
print(f"첫 위험 수치: {i + 1}번째 측정, {k_values[i]}mEq/L")
# 첫 위험 수치: 4번째 측정, 6.2mEq/L
```

### continue: 이번 회차만 건너뛰기 (실습 5-2)

`i += 1`은 반드시 **`continue`보다 위에** 씁니다. 아래에 두면 건너뛰어져서 `i`가 멈추고 무한 루프가 됩니다.

```python
# "측정불가"를 빼고 평균 혈당 구하기
glucose_log = [145, "측정불가", 162, 138, "측정불가", 155]
i = 0
total = 0
count = 0
while i < len(glucose_log):
    glucose = glucose_log[i]
    i += 1                      # continue보다 먼저
    if glucose == "측정불가":
        continue
    total += glucose
    count += 1
print("유효 측정", count, "회, 평균 혈당", total / count)
# 유효 측정 4 회, 평균 혈당 150.0
```

### while True + break: 일부러 쓰는 무한 루프 (실습 5-2)

언제 끝날지 모르지만 특정 조건이 되면 끝낼 때 씁니다.

```python
# 92kg에서 한 달에 1.5kg씩 감량, 80kg 이하까지 몇 달?
weight = 92.0
months = 0
while True:
    if weight <= 80:
        break
    weight -= 1.5
    months += 1
print(f"{months}개월 뒤 {weight} kg 도달")   # 8개월 뒤 80.0 kg 도달
```

### 올바른 값이 나올 때까지 묻기 (실습 5-3)

`input()`의 결과는 항상 문자열이므로 `int()`나 `float()`로 바꿔야 합니다.

```python
while True:
    hr = int(input("맥박을 입력해주세요 (30 ~ 250)"))
    if 30 <= hr <= 250:
        break
    print(f"{hr} 은(는) 잘못된 값입니다. 다시 입력하세요.")
print(f"기록된 맥박: {hr}회/분")
```

### 횟수 제한: 비밀번호 3회 (실습 5-4)

시도 횟수를 세는 변수와 성공 여부를 기억하는 변수를 함께 씁니다.

```python
PASSWORD = "med2026!"    # 대문자 이름 = 바꾸지 않을 값(상수)
tries = 0                # 시도 횟수
logged_in = False        # 성공 여부

while tries < 3:
    pw = input("비밀번호:").strip()    # 양쪽 공백 제거
    tries += 1
    if pw == PASSWORD:
        logged_in = True
        break
    print(f"비밀번호 오류 ({tries}/3)")

if logged_in:
    print("로그인 성공!")
else:
    print("계정 잠금")
```

## for문

for문은 목록에서 값을 하나씩 꺼내 변수에 담고, 값이 다 떨어지면 끝납니다. 목록은 복수형, 꺼낸 값은 단수형으로 지으면 읽기 쉽습니다: `for temp in temps:`

### 이터러블: for문에 넣을 수 있는 것

| 타입 | 꺼내지는 것 | 순서 |
| --- | --- | --- |
| 리스트, 튜플 | 요소 하나씩 | 있음 |
| 문자열 | 글자 하나씩 | 있음 |
| 딕셔너리 | 키 하나씩 (키와 값은 `.items()`) | 넣은 순서 |
| 집합 | 요소 하나씩 | 없음 |

숫자와 bool은 이터러블이 아니어서 `for i in 5:`는 `TypeError`가 납니다. 5번 반복하려면 `range(5)`를 씁니다.

### 누적 패턴 4가지

시작값은 for문 **위에** 씁니다. 안에 쓰면 반복할 때마다 초기화됩니다.

| 패턴 | 시작값 | 반복할 코드 |
| --- | --- | --- |
| 합계 | `total = 0` | `total += v` |
| 개수 | `count = 0` | `if 조건: count += 1` |
| 최댓값 | `highest = values[0]` | `if v > highest: highest = v` |
| 모으기 | `result = []` | `result.append(v)` |

### 누적 패턴 실습 (실습 5-5)

```python
# (1) 개수: 37.5 이상인 체온
temps = [36.8, 37.6, 38.4, 37.1, 39.0, 36.5]
fever_count = 0
for temp in temps:
    if temp >= 37.5:
        fever_count += 1
print("발열 측정:", fever_count, "회")      # 3 회

# (2) 합계: 하루 섭취량
intakes = [250, 180, 1000, 200, 150]
total_intake = 0
for intake in intakes:
    total_intake += intake
print("총 섭취량:", total_intake, "mL")     # 1780 mL

# (3) 개수: 크레아티닌 1.2 초과
creatinine = [0.9, 1.5, 1.1, 2.3, 0.8, 1.3]
abnormal = 0
for cr in creatinine:
    if cr > 1.2:
        abnormal += 1
print("크레아티닌 이상:", abnormal, "명")   # 3 명

# (4) 문자열 이어 붙이기: 빈 문자열에서 시작
symptoms = ["발열", "기침", "호흡곤란"]
text = ""
for s in symptoms:
    text += s + " "
print(text)                                 # 발열 기침 호흡곤란
```

### 문자열·튜플·딕셔너리 꺼내기 (실습 5-5)

```python
# (5) 문자열: 한 글자씩
dna = "ATGCGCATTA"
gc_count = 0
for gc in dna:
    if gc == "G" or gc == "C":    # 또는 gc in ["G", "C"]
        gc_count += 1
print(f"GC 개수: {gc_count}, GC 비율: {gc_count / len(dna):.0%}")
# GC 개수: 4, GC 비율: 40%

# (6) 튜플이 담긴 리스트: 꺼내면서 언패킹
bp_records = [(120, 80), (150, 90), (110, 70)]
pulse_pressures = []
for sbp, dbp in bp_records:
    pulse_pressures.append(sbp - dbp)
print("맥압:", pulse_pressures)             # [40, 60, 40]

# (7) 딕셔너리: 키와 값을 함께
lab = {"Na": 138, "K": 4.1, "Cl": 101}
lines = []
for key, value in lab.items():
    lines.append(f"{key} = {value}")
print(lines)                                # ['Na = 138', 'K = 4.1', 'Cl = 101']
```

### range: 숫자 반복 (실습 5-6)

| 사용법 | 만들어지는 숫자 |
| --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(1, 6)` | 1, 2, 3, 4, 5 |
| `range(0, 24, 6)` | 0, 6, 12, 18 |
| `range(10, 0, -2)` | 10, 8, 6, 4, 2 |

```python
# (1) 1일차 ~ 7일차
days = []
for day in range(1, 8):
    days.append(f"{day}일차")

# (2) 0시부터 4시간마다 측정 시각
check_times = []
for hour in range(0, 24, 4):
    check_times.append(f"{hour}시")
print("측정 시각:", check_times)
# ['0시', '4시', '8시', '12시', '16시', '20시']
```

### enumerate와 zip (실습 5-7)

```python
# (1) enumerate: 1번부터 번호 붙이기
waiting = ["김길동", "이길동", "박길동"]
board = []
for i, name in enumerate(waiting, start=1):
    board.append(f"{i}번 {name}")
print(board)    # ['1번 김길동', '2번 이길동', '3번 박길동']

# (2) enumerate + break: 처음으로 혈당 300 이상인 순서
glucose = [180, 220, 290, 315, 340]
first_high = -1          # 못 찾았을 때를 위한 시작값
for i, g in enumerate(glucose):
    if g >= 300:
        first_high = i
        break
print(f"첫 고혈당 위험: {first_high + 1}번째 측정")    # 4번째 측정

# (3) zip: 이름과 체온을 짝지어 38도 이상만 모으기
names = ["길동", "철수", "영희", "민수"]
temps = [37.9, 36.4, 38.6, 36.9]
fever_patients = []
for name, temp in zip(names, temps):
    if temp >= 38.0:
        fever_patients.append(name)
print("발열 환자:", fever_patients)    # ['영희']
```

### 중첩 for문 (실습 5-8)

바깥 for가 한 번 도는 동안 안쪽 for는 처음부터 끝까지 돕니다. 전체 반복 횟수는 **바깥 × 안쪽**입니다.

```python
# 구구단 2단, 3단: 2 × 9 = 18번 반복
for dan in range(2, 4):
    for num in range(1, 10):
        print(f"{dan} x {num} = {dan * num}")
    print()              # 한 단이 끝나면 줄 바꿈

# 강의 예제: 흑백 영상의 픽셀 밝기 합계 (3행 × 3픽셀 = 9번)
image = [[10, 20, 30], [40, 200, 50], [60, 70, 80]]
total = 0
for row in image:        # 행 꺼내기
    for pixel in row:    # 픽셀 꺼내기
        total += pixel
print("밝기 합계:", total)    # 560
```

## 리스트 컴프리헨션

리스트를 만드는 for문을 한 줄로 줄인 것입니다: `[담을 값 for 변수 in 목록 if 조건]`

읽을 때는 **for**(하나씩 꺼내서) → **if**(조건에 맞으면) → **맨 앞**(이 값을 담는다) 순서로 봅니다.

| 하고 싶은 일 | 코드 |
| --- | --- |
| 모두 변환 | `[x * 2 for x in a]` |
| 골라내기 | `[x for x in a if x > 0]` |
| 골라서 변환 | `[x * 2 for x in a if x > 0]` |
| 조건에 따라 다르게 변환 | `[x if x > 0 else 0 for x in a]` |

골라내는 `if`는 맨 뒤, 값을 바꾸는 `if ~ else`는 for 앞에 씁니다.

### 모두 변환 (실습 5-9)

```python
# (1) 체중 lb → kg, 소수점 첫째 자리까지
weights_lb = [150, 180, 120]
weights_kg = [round(w * 0.4536, 1) for w in weights_lb]
# [68.0, 81.6, 54.4]

# (3) 진단명 정리: 양쪽 공백 제거 + 대문자
raw = ["  Pneumonia", "SEPSIS ", " uti "]
clean = [s.strip().upper() for s in raw]
# ['PNEUMONIA', 'SEPSIS', 'UTI']

# (5) 픽셀 0~255 → 0~1 정규화, 소수점 둘째 자리까지
row = [0, 51, 102, 255]
normalized = [round(p / 255, 2) for p in row]
# [0.0, 0.2, 0.4, 1.0]
```

### 골라내기 (실습 5-9)

```python
# (2) 수축기 혈압 140 이상만
sbp_list = [128, 145, 132, 160, 118, 141]
hypertensive = [sbp for sbp in sbp_list if sbp >= 140]
# [145, 160, 141]

# (4) 영상 파일만 (.png 또는 .dcm)
files = ["P001.png", "readme.txt", "P002.dcm", "labels.csv", "P003.png"]
images = [file for file in files if file.endswith(".png") or file.endswith(".dcm")]
# ['P001.png', 'P002.dcm', 'P003.png']
```

Pythonic의 핵심은 "짧게"가 아니라 **"읽기 쉽게"** 입니다. 한 줄이 복잡해지면 일반 for문을 씁니다.

### 내일 다시 볼 내용

| 종류 | 형태 | 특징 |
| --- | --- | --- |
| 집합 컴프리헨션 | `{x for x in a}` | 중복 제거, 순서 없음 |
| 딕셔너리 컴프리헨션 | `{k: v for k, v in ...}` | 키와 값의 쌍 |
| 제너레이터 | `(x for x in a)` | 튜플이 아님, 하나씩 만들고 한 번만 사용 |

## 종합 실습: 일주일 걸음 수 리포트

`zip`, 합계 패턴, 모으기 패턴, `if ~ elif ~ else`를 한 번에 쓰는 문제입니다.

```python
days = ["월", "화", "수", "목", "금", "토", "일"]
steps = [8500, 4200, 10300, 6700, 3900, 10000, 5400]

total = 0         # 합계 패턴
good_days = []    # 모으기 패턴

for day, step in zip(days, steps):
    total += step

    if step >= 8000:
        status = "목표 달성"
        good_days.append(day)
    elif step >= 5000:        # 5,000 이상 8,000 미만
        status = "조금 부족"
    else:
        status = "운동 필요"

    print(f"{day}요일: {step}보 → {status}")

average = total / len(steps)

print("-" * 30)
print(f"하루 평균: {average:.0f}보")                          # 7000보
print(f"목표 달성: {good_days} ({len(good_days)}일)")        # ['월', '수', '토'] (3일)
```

- `elif`는 앞의 `if`가 거짓일 때만 확인하므로 `step >= 5000`만 써도 됩니다.
- `7` 대신 `len(steps)`를 쓰면 기록한 날짜 수가 바뀌어도 코드를 고칠 필요가 없습니다.

## 필기와 실습에서 보완할 점

- **break와 무한 루프:** break가 꼭 필요한 것은 `while True`처럼 조건이 항상 참일 때입니다. 일반 while문은 `i += 1` 같은 변화 코드가 있으면 break 없이도 끝납니다.
- **내장 함수:** import 없이 바로 쓸 수 있는 함수입니다. `print()`, `len()`, `sum()`, `max()`, `range()`, `zip()` 등이 있습니다. `append()`는 리스트에 붙여 쓰는 메서드입니다.
- **`:.0%`의 뜻:** 소수점 아래 0자리 퍼센트입니다. `:.1%`로 쓰면 `40.0%`가 됩니다.
- **실습 5-6 (2):** 측정 시각이므로 노트북의 `시간`을 이 문서에서는 `시`로 고쳤습니다.
- **찾는 값이 없을 때:** 실습 5-2의 break 코드는 `IndexError`가 나고, 5-7 (2)는 “0번째 측정”으로 출력됩니다. 출력하기 전에 찾았는지 확인하면 안전합니다.

```python
# 실습 5-7 (2) 보완
if first_high != -1:
    print(f"첫 고혈당 위험: {first_high + 1}번째 측정")
else:
    print("300 이상인 측정값이 없습니다.")
```

## 셀프 체크

1. while문의 3요소는?
2. `range(1, 8)`의 마지막 숫자는?
3. 딕셔너리를 그냥 for문에 넣으면 나오는 것은?
4. `[x for x in [3, -1, 5] if x > 0]`의 결과는?
5. while문에서 `i += 1`은 `continue`의 위와 아래 중 어디에 써야 할까?

**정답:** 1) 시작값·조건·변화, 2) 7, 3) 키, 4) `[3, 5]`, 5) 위
