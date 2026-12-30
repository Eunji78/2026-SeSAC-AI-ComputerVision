# Day 6 정리: Python 함수

> ✏️ 표시는 수업 중 직접 적은 메모

## 1. 함수 기본

✏️ 자주 쓰는 코드를 하나로 묶어 필요할 때마다 불러 쓰는 것

기준이 바뀌어도 한 곳만 고치면 됩니다. `len`, `max`처럼 미리 만들어진 것은 **내장함수**이고, 직접 만들 때는 `def`를 씁니다.

```python
def greet_patient(name):       # name: 매개변수(값을 받는 변수)
    print(f"{name}님, 들어오세요.")

greet_patient("김철수")         # "김철수": 인수(실제로 넣는 값)
```

- `def`는 등록만 합니다. **정의한 뒤 괄호를 붙여 호출해야** 실행됩니다.
- 매개변수가 없어도 괄호는 써야 합니다.
- 인수는 **순서대로** 들어갑니다. `show_info(20, "홍길동")`은 `20, 홍길동세`가 됩니다.
- ✏️ `pass`는 아직 못 정한 자리를 채우며, `if`, `for`, `class`에서도 쓸 수 있습니다.

## 2. print와 return ⭐

| | `print` | `return` |
|---|---|---|
| 하는 일 | 화면에 보여주기만 함 | 호출한 곳으로 값을 돌려줌 |
| 저장·계산 | 불가 | 가능 |

```python
def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

result1 = add_print(1, 1)    # 화면에 2 출력
print(result1)               # None
result2 = add_return(2, 2)   # 화면에 아무것도 안 나옴
print(result2)               # 4
```

- `return`이 꼭 있어야 하는 것은 아니며, 없으면 `None`을 돌려줍니다.
- ✏️ `return`은 `break`와 비슷합니다. 다만 `break`는 반복문만, `return`은 **함수 전체**를 끝냅니다. 그래서 `check_temp`에 `else`가 없어도 됩니다.
- 여러 값은 튜플로 돌려주고 언패킹으로 받습니다: `low, high, avg = summarize(numbers)`

## 3. 인수를 넣는 여러 방법

| 방법 | 실습 예시 | 기억할 점 |
|---|---|---|
| 기본값 | `def total_water(cups, ml=200)` | 생략하면 200, **뒤쪽에** 배치 |
| 키워드 인수 | `total_water(ml=500, cups=3)` | 순서 무관, 위치 인수보다 뒤에 |
| `*args` | `mean_bp(118, 122, 126)` | **튜플**로 모음 |
| `**kwargs` | `find_abnormal(WBC=12.3, Hb=13.0)` | **딕셔너리**로 모음 |

✏️ 이름보다 `*`이 한 개인지 두 개인지가 중요합니다. 실습에서도 `*values`, `**results`로 썼습니다.

## 4. 타입 힌트와 docstring

```python
def bmi(weight_kg: float, height_m: float) -> float:
    """BMI = 체중(kg) / 키(m)²"""
    return weight_kg / height_m ** 2
```

- **타입 힌트**는 설명일 뿐이라 다른 타입을 넣어도 검사하지 않습니다. `int`로 적은 `add("3", "5")`도 `35`가 나옵니다.
- 자주 쓰는 형태는 `list[int]`, `dict[str, float]`, `tuple[int, int]`, `str | None`입니다.
- **docstring**은 `help(bmi)`로 봅니다. 키가 m인지 cm인지처럼 **단위**를 적어 두면 좋습니다.

## 5. 변수의 범위: LEGB ⭐

변수를 **안쪽에서 바깥쪽으로** 찾아, 가장 먼저 찾은 것을 씁니다.

| 순서 | 범위 | 실습 6-5에서 |
|---|---|---|
| **L** 지역 | 지금 실행 중인 함수 안 | `inner`의 `a = 1` |
| **E** 감싸는 함수 | 바깥쪽 함수 안 | `outer`의 `b = 200` |
| **G** 전역 | 함수 밖 | `a = 10`, `b = 20` |
| **B** 내장 | Python이 만든 이름 | `max` |

실습 6-5의 예측(`1 200` / `10 200` / `10 20` / `20`)은 모두 맞았습니다.

| 하려는 일 | 결과 |
|---|---|
| 함수 안에서 전역 변수 읽기 | 가능 |
| 함수 밖에서 지역 변수 쓰기 | `NameError` |
| 함수 안에서 `count = count + 1` | `UnboundLocalError` |
| `max = 100` 뒤에 `max([1, 2])` | `TypeError`, `del max`로 복구 |

세 번째는 대입하는 순간 `count`가 지역 변수로 취급되는데 아직 값이 없어서 납니다. 값은 **인수로 받고 `return`으로 돌려주는 것**이 좋습니다.

## 6. 함수 조합

작은 함수를 묶어 큰 작업을 만듭니다.

- **6-6**: `bmi()` → `classify_bmi()` → `bmi_report()`
- **종합 실습**: 판정 함수 4개 → `triage_report()`
- **영상 AI**: 불러오기 → 자르기 → 크기 맞추기 → 정규화 → 예측

`qsofa`에서 조건 세 개를 더할 수 있는 것은 `True`가 1, `False`가 0으로 계산되기 때문입니다.

## 7. lambda

✏️ `def` 없이 한 줄로 만드는 함수로, 잠깐 쓸 함수를 넘길 때 쓰고 `return`은 쓰지 않음

```python
square = lambda x: x ** 2
bigger = lambda a, b: a if a > b else b
```

### 기준 정하기 (`key=`)

환자가 한 명씩 `p`에 들어가고, 돌려준 값이 기준이 됩니다.

```python
sorted(patients, key=lambda p: p["arrival"])             # 도착순
sorted(patients, key=lambda p: p["pain"], reverse=True)  # 통증 높은 순
min(patients, key=lambda p: p["age"])                    # 가장 어린 환자
max(probs, key=lambda k: probs[k])                       # 확률이 가장 높은 진단(argmax)
```

`"09:05"` 같은 시각은 문자열이지만 자릿수가 같아서 올바르게 정렬됩니다.

### map과 filter

| | 하는 일 | 리스트 컴프리헨션 |
|---|---|---|
| `list(map(lambda n: n * 2, numbers))` | 모든 값에 적용 | `[n * 2 for n in numbers]` |
| `list(filter(lambda n: n % 2 == 0, numbers))` | 조건에 맞는 값만 | `[n for n in numbers if n % 2 == 0]` |

✏️ `list()`로 감싸야 보입니다. `map`은 값을 바로 계산하지 않고 준비만 해 두기 때문에, 그냥 출력하면 `<map object ...>`가 나옵니다.

## 8. 데코레이터 (예습)

✏️ 원래 함수는 그대로 두고, 앞뒤에 기능을 덧붙여 주는 함수

```python
import time

def timer(func):               # ① 꾸밀 함수를 받음
    def wrapper():             # ② 포장한 새 함수
        start = time.time()
        func()                 # ③ 원래 함수 실행
        end = time.time()
        print(f"실행 시간: {end - start:.5f}초")
    return wrapper             # ④ 포장한 함수를 돌려줌

@timer                         # greet = timer(greet)와 같은 뜻
def greet():
    print("안녕하세요!")

greet()                        # 인사말 + 실행 시간 출력
```

- `greet`는 함수 자체, `greet()`는 실행입니다. 그래서 `return wrapper`에도 괄호가 없습니다.
- `wrapper`가 `func`를 쓸 수 있는 것은 LEGB의 **E** 덕분입니다.
- 지금은 `@`를 보고 "기능을 덧씌웠구나" 하고 읽을 수 있으면 충분합니다.

## 9. 노트북에서 고칠 점

- **6-1 주석 "매개변수 X"**: 지금 `greet(name)`에는 매개변수가 있어서 `greet()`로 부르면 에러가 납니다.
- **6-1 `result1` 주석**: `None`이 나오는 이유는 실행 순서가 아니라 **`return`이 없어서**입니다.
- **6-2 `calculate_map`**: 힌트는 `float`인데 `int()`가 소수점을 버립니다. `round(..., 1)`이면 93.3이 됩니다.
- **6-6 `{value: .1f}`**: 콜론 뒤 공백 때문에 출력이 두 칸 벌어집니다.
- **6-5, 6-8**: 저장된 실행 결과가 없으니 직접 돌려보세요.

## 10. LEGB 문제

각 문제는 따로 실행한다고 생각하고, 결과나 에러를 예측해 보세요.

### 문제 1

```python
x, y, z = 1, 2, 3
def outer():
    y = 20
    def inner():
        z = 300
        print(x, y, z)
    inner()
    print(x, y, z)
outer()
print(x, y, z)
```

### 문제 2

```python
temp = 36.5
def check(temp):
    temp = temp + 1
    return temp
print(check(38.0))
print(temp)
```

### 문제 3

```python
def make():
    name = "김철수"
make()
print(name)
```

### 문제 4

```python
limit = 38.0
def check(temp):
    if temp >= limit:
        limit = 39.0
    return limit
print(check(38.5))
```

### 문제 5

```python
def biggest(max):
    return max([1, 2, 3])
print(biggest(10))
```

### 정답

<details>
<summary>정답 보기</summary>

1. `1 20 300` / `1 20 3` / `1 2 3`: `inner`의 `z`와 `outer`의 `y`는 각자의 함수 밖에 영향을 주지 않습니다.
2. `39.0` / `36.5`: 매개변수 `temp`는 지역 변수라 전역 `temp`는 그대로입니다.
3. `NameError`: `name`은 지역 변수입니다. `return name`으로 돌려주고 변수로 받아야 합니다.
4. `UnboundLocalError`: 아래에 `limit = 39.0`이 있어서 **함수 전체에서** `limit`이 지역 변수가 됩니다. 그래서 `if`에서 읽을 때 이미 에러가 납니다.
5. `TypeError`: 매개변수 `max`(L)가 내장 `max`(B)보다 먼저 찾아져 `10([1, 2, 3])`을 부르는 셈입니다. 매개변수 이름을 바꿔야 합니다.

</details>
