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

### 기본 구조

```python
count = 1             # 시작값
while count <= 3:     # 조건
    print(count)
    count += 1        # 변화
```

### break: 즉시 멈추기

`break`를 만나면 조건과 상관없이 반복문을 빠져나옵니다.

```python
numbers = [1, 3, 5, 7, 9]
i = 0
while i < len(numbers):
    if numbers[i] == 5:
        break            # 찾았으므로 종료 (7, 9는 확인 안 함)
    i += 1
```

### continue: 이번 회차만 건너뛰기

`i += 1`은 반드시 **`continue`보다 위에** 씁니다. 아래에 두면 건너뛰어져서 `i`가 멈추고 무한 루프가 됩니다.

```python
numbers = [1, 2, 3, 4, 5]
i = 0
while i < len(numbers):
    num = numbers[i]
    i += 1               # continue보다 먼저
    if num % 2 == 0:
        continue         # 짝수는 건너뜀
    print(num)           # 1, 3, 5
```

### while True + break: 일부러 쓰는 무한 루프

언제 끝날지 모르지만 특정 조건이 되면 끝낼 때 씁니다.

`input()`의 결과는 항상 문자열이므로 `int()`나 `float()`로 바꿔야 합니다.

```python
# 올바른 값이 나올 때까지 다시 묻기
while True:
    temp = float(input("체온 (30~45): "))
    if 30 <= temp <= 45:
        break
    print("다시 입력하세요.")
```

### 횟수 제한: 최대 3번까지만 묻기

시도 횟수를 세는 변수와 성공 여부를 기억하는 변수를 함께 씁니다.

```python
tries = 0            # 시도 횟수
success = False      # 성공 여부
while tries < 3:
    sbp = int(input("수축기 혈압: "))
    tries += 1
    if 50 <= sbp <= 250:
        success = True
        break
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

### 두 값을 함께 꺼내기

```python
# 튜플이 담긴 리스트: 꺼내면서 바로 언패킹
for name, temp in [("철수", 38.2), ("영희", 36.9)]:
    print(name, temp)

# 딕셔너리: 키와 값을 함께
for key, value in {"name": "김철수", "age": 45}.items():
    print(key, value)
```

### range: 숫자 반복

| 사용법 | 만들어지는 숫자 |
| --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 |
| `range(1, 6)` | 1, 2, 3, 4, 5 |
| `range(0, 24, 6)` | 0, 6, 12, 18 |
| `range(10, 0, -2)` | 10, 8, 6, 4, 2 |

### enumerate와 zip

```python
names = ["김철수", "이영희", "박민수"]
temps = [38.2, 36.9, 37.8]

for no, name in enumerate(names, start=1):   # 번호 + 값
    print(no, name)                          # 1 김철수 ...

for name, temp in zip(names, temps):         # 같은 위치끼리
    print(name, temp)                        # 김철수 38.2 ...
```

### 중첩 for문

바깥 for가 한 번 도는 동안 안쪽 for는 처음부터 끝까지 돕니다. 전체 반복 횟수는 **바깥 × 안쪽**입니다.

```python
# 흑백 영상의 픽셀 밝기 합계: 3행 × 3픽셀 = 9번
image = [[10, 20, 30], [40, 200, 50], [60, 70, 80]]
total = 0
for row in image:        # 행 꺼내기
    for pixel in row:    # 픽셀 꺼내기
        total += pixel
print(total)             # 560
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

```python
temps = [36.5, 38.2, 37.0, 38.9]

# 일반 for문
fevers = []
for temp in temps:
    if temp >= 38.0:
        fevers.append(temp)

# 리스트 컴프리헨션: 결과는 같음
fevers = [temp for temp in temps if temp >= 38.0]   # [38.2, 38.9]
```

Pythonic의 핵심은 "짧게"가 아니라 **"읽기 쉽게"** 입니다. 한 줄이 복잡해지면 일반 for문을 씁니다.

### 내일 다시 볼 내용

| 종류 | 형태 | 특징 |
| --- | --- | --- |
| 집합 컴프리헨션 | `{x for x in a}` | 중복 제거, 순서 없음 |
| 딕셔너리 컴프리헨션 | `{k: v for k, v in ...}` | 키와 값의 쌍 |
| 제너레이터 | `(x for x in a)` | 튜플이 아님, 하나씩 만들고 한 번만 사용 |

## 헷갈리기 쉬운 점

- **break와 무한 루프:** break가 꼭 필요한 것은 `while True`처럼 조건이 항상 참일 때입니다. 일반 while문은 `i += 1` 같은 변화 코드가 있으면 break 없이도 끝납니다.
- **내장 함수:** import 없이 바로 쓸 수 있는 함수입니다. `print()`, `len()`, `sum()`, `max()`, `range()`, `zip()` 등이 있습니다. `append()`는 리스트에 붙여 쓰는 메서드입니다.
- **`:.0%`의 뜻:** 소수점 아래 0자리 퍼센트입니다. 0.4를 `:.0%`로 쓰면 `40%`, `:.1%`로 쓰면 `40.0%`가 됩니다.

## 셀프 체크

1. while문의 3요소는?
2. `range(1, 8)`의 마지막 숫자는?
3. 딕셔너리를 그냥 for문에 넣으면 나오는 것은?
4. `[x for x in [3, -1, 5] if x > 0]`의 결과는?
5. while문에서 `i += 1`은 `continue`의 위와 아래 중 어디에 써야 할까?

**정답:** 1) 시작값·조건·변화, 2) 7, 3) 키, 4) `[3, 5]`, 5) 위
