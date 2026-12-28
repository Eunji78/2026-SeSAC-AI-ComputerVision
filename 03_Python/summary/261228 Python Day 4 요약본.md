# Python Day 4 상세 정리: 불리언과 조건문

> 학습일: 2026-12-28
>
> **한 줄 요약:** 비교·논리 연산으로 참/거짓을 만들고, `if`문으로 그 결과에 따라 실행할 코드를 고른다.

## 목차

1. 불리언(bool)
2. Truthy와 Falsy
3. 자료형 총정리
4. 객체 복사
5. 제어문과 if문
6. 자주 하는 실수
7. 실습 정리

---

## 1. 불리언(bool)

`True`(참)와 `False`(거짓)만 갖는 자료형입니다. 첫 글자는 반드시 대문자이며, `true`, `TRUE`는 인식하지 못합니다.

```python
has_fever = False
print(type(has_fever))   # <class 'bool'>
```

### 비교 연산자

결과는 항상 `True` 또는 `False`입니다.

| 연산자 | 뜻 | 예시 | 결과 |
|---|---|---|---|
| `==` | 같다 | `38.2 == 38.2` | True |
| `!=` | 다르다 | `"A+" != "O+"` | True |
| `>` | 크다 | `38.2 > 38.0` | True |
| `<` | 작다 | `90 < 60` | False |
| `>=` | 크거나 같다 | `140 >= 140` | True |
| `<=` | 작거나 같다 | `95 <= 94` | False |

비교 결과는 변수에 담을 수 있고, 범위도 한 줄로 비교할 수 있습니다.

```python
has_fever = temp >= 38.0
wbc_normal = 4.0 <= wbc <= 10.0
```

### 논리 연산자

| A | B | `A and B` | `A or B` |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

- `not`은 결과를 뒤집습니다.
- 계산 순서는 **비교 → `not` → `and` → `or`** 이고, 괄호가 있으면 괄호가 먼저입니다.

**실습 4-2 풀이**

| 식 | 계산 과정 | 결과 |
|---|---|---|
| `not a or b` (a=True, b=False) | `False or False` | False |
| `a and b or c` (True, False, True) | `False or True` | True |
| `not (a or b) and c` (False, False, True) | `not False and True` → `True and True` | True |

### True는 1, False는 0

만족한 기준의 개수를 셀 때 유용합니다.

```python
print(True + True + False)              # 2
print(sum([True, False, True, True]))   # 3

count = (temp >= 38.0) + (age > 65) + (hb < 12.0)   # 괄호 필수
```

**SIRS(전신염증반응증후군) 실습:** 아래 4가지를 모두 만족해 `sirs_count`는 4입니다.

- 체온 38.6: 38.0 초과 또는 36.0 미만
- 맥박 112: 90 초과
- 호흡수 24: 20 초과
- WBC 13.5: 12.0 초과 또는 4.0 미만

---

## 2. Truthy와 Falsy

불리언이 아닌 값도 조건 자리에서는 참이나 거짓으로 평가됩니다. `bool()`로 확인할 수 있습니다.

- **Falsy:** 조건문에서 거짓으로 평가되는 값
- **Truthy:** 조건문에서 참으로 평가되는 값

| 값 | 결과 | 이유 |
|---|---|---|
| `0`, `0.0` | False | 숫자 0 |
| `""`, `[]`, `()`, `{}`, `set()` | False | 비어 있음 |
| `None` | False | 값이 없음 |
| `" "` | True | 공백도 문자 |
| `"False"`, `"[]"` | True | 내용과 상관없이 빈 문자열이 아님 |
| `[0]` | True | 요소가 1개 있음 |
| `-1` | True | 0이 아닌 숫자 |

```python
if pending_tests:        # 비어 있지 않으면
    print("남은 검사:", pending_tests)
if not doctor_note:      # 비어 있으면
    print("의사 메모 없음")
```

---

## 3. 자료형 총정리

| 자료형 | 예 | 순서 | 직접 변경 | 중복 | 꺼내기 | 의료 데이터 예 |
|---|---|---|---|---|---|---|
| `int` | `30` | - | - | - | - | 나이, 맥박 |
| `float` | `36.8` | - | - | - | - | 체온, AI 예측 확률 |
| `str` | `"abc"` | ✅ | ❌ | ✅ | `s[0]` | 이름, 진단명 |
| `list` | `[1, 2]` | ✅ | ✅ | ✅ | `a[0]` | 활력징후 기록, 픽셀 행 |
| `tuple` | `(1, 2)` | ✅ | ❌ | ✅ | `t[0]` | 정상 범위, 영상 shape |
| `dict` | `{"a": 1}` | ✅ | ✅ | 키 ❌ | `d["a"]` | 환자 정보, 검사 결과표 |
| `set` | `{1, 2}` | ❌ | ✅ | ❌ | 불가 | 증상 종류, 알레르기 |
| `bool` | `True` | - | - | - | - | 양성/음성 |

---

## 4. 객체 복사

### 불변 객체: `int`, `float`, `str`, `bool`, `tuple`

값을 바꾸면 새 객체가 만들어져 원본이 그대로입니다. 별도의 복사가 필요 없습니다.

```python
a = 10
b = a
b += 1       # b만 새 객체 11로 옮겨 감
print(a)     # 10
```

### 가변 객체: `list`, `dict`, `set`

같은 객체 안의 내용이 바뀝니다. `=`로 넣으면 복사되지 않습니다.

```python
# ❌ 복사가 아님: 같은 리스트에 이름표만 추가
original = ["A", "B", "C"]
backup = original
backup.append("D")
print(original)          # ['A', 'B', 'C', 'D']
```

```python
# ✅ 얕은 복사: 새 리스트를 만듦
original = ["A", "B", "C"]
backup = original.copy()
backup.append("D")
print(original)          # ['A', 'B', 'C']
```

### 얕은 복사와 깊은 복사

| 방법 | 새로 만드는 범위 | 언제 쓰나 |
|---|---|---|
| `a.copy()` (얕은 복사) | 바깥 그릇만 | 한 겹짜리 데이터 |
| `copy.deepcopy(a)` (깊은 복사) | 안쪽 리스트·딕셔너리까지 모두 | 여러 겹으로 중첩된 데이터 |

```python
import copy
ward = [["김철수", 45], ["이영희", 32]]

shallow = ward.copy()
shallow[0][1] = 46       # 원본도 46으로 바뀜 (안쪽 리스트를 공유)

deep = copy.deepcopy(ward)
deep[1][1] = 33          # 원본은 32 그대로
```

> **Computer Vision에서 중요:** 밝기 조정, 자르기 같은 전처리는 `image.copy()`로 만든 복사본에서 작업해야 원본 영상이 안전합니다.

---

## 5. 제어문과 if문

| 제어문 | 하는 일 | 분류 |
|---|---|---|
| `if` | 조건에 따라 골라서 실행 | 조건문 |
| `while` | 조건이 참인 동안 반복 | 반복문 |
| `for` | 값을 하나씩 꺼내며 반복 | 반복문 |

### 기본 구조

1. `if` 뒤에 조건을 씁니다.
2. 줄 끝에 콜론 `:`을 붙입니다.
3. 실행할 코드는 스페이스 4칸 들여씁니다(PEP 8 권장). 들여쓴 줄은 그 `if`에 소속됩니다.

```python
if temp >= 38.0:
    print("발열이 있습니다.")            # 참일 때만 실행
    print("해열제 투여를 고려하세요.")   # 참일 때만 실행
print("측정 완료")                       # 항상 실행
```

- `temp = 38.4`: 세 줄 모두 출력
- `temp = 36.5`: `if` 블록을 건너뛰고 "측정 완료"만 출력

### if-else와 기본값 방식

`else` 뒤에는 조건을 쓰지 않습니다. 아래 두 코드는 결과가 같습니다.

```python
# if-else
if sbp >= 140:
    message = "고혈압 의심"
else:
    message = "정상"

# 기본값을 먼저 정하고 조건이 맞을 때만 변경
message = "정상"
if sbp >= 140:
    message = "고혈압 의심"
```

### elif: 처음 참인 곳에서 멈춤

갈래가 3개 이상일 때 씁니다. 마지막 `else`는 모든 조건이 거짓일 때 실행됩니다.

```python
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"
```

| score | `>= 90` | `>= 80` | else | 결과 |
|---|---|---|---|---|
| 95 | True, 멈춤 | 확인 안 함 | 확인 안 함 | A |
| 85 | False | True, 멈춤 | 확인 안 함 | B |
| 70 | False | False | 실행 | C |

- **순서가 중요한 이유:** `>= 80`을 먼저 쓰면 95점도 B가 됩니다. `>=`로 나눌 때는 높은 기준부터 씁니다.
- **범위를 다 쓰지 않아도 되는 이유:** `elif`까지 왔다면 앞 조건은 이미 거짓입니다. 그래서 `100 <= glucose < 126` 대신 `glucose >= 100`만 써도 됩니다.

### if 여러 개와 if-elif의 차이

`score = 95`이고 기준이 90, 80, 70일 때:

| 방식 | 동작 | 출력 |
|---|---|---|
| `if` 3개 | 각각 따로 검사 | A, B, C |
| `if-elif` | 처음 참인 하나만 실행 | A |

### 중첩 if와 and

특정 조건이 참일 때, 그 안에서 추가 조건을 확인합니다. 안쪽 코드는 8칸 들여씁니다.

```python
if temp >= 38.0:
    if age_months < 3:
        action = "생후 3개월 미만 발열 → 응급"
    else:
        action = "해열제 투여 후 경과 관찰"
else:
    action = "정상 체온"
```

`and`로 합치면 들여쓰기가 줄지만, `and` 조건 하나만 쓰면 나머지 경우에는 아무것도 실행되지 않습니다. 모든 경우를 처리하려면 이렇게 씁니다.

```python
if temp >= 38.0 and age_months < 3:
    action = "생후 3개월 미만 발열 → 응급"
elif temp >= 38.0:
    action = "해열제 투여 후 경과 관찰"
else:
    action = "정상 체온"
```

### in, not in

```python
if complaint in red_flags:          # 목록에 있으면
    triage = "긴급"
if item not in measured_items:      # 목록에 없으면
    print(f"{item} 측정이 필요합니다.")
```

### 한 줄 if (조건부 표현식)

형식은 `값1 if 조건 else 값2`입니다. 조건이 참이면 값1, 거짓이면 값2입니다.

```python
cancer_prob = 0.34
result = "암 의심" if cancer_prob >= 0.5 else "암 가능성 낮음"   # 암 가능성 낮음
```

### 기준값(threshold)

AI는 확률을 내놓고, 어디서부터 "의심"으로 볼지는 조건문의 기준값이 정합니다.

| 폐렴 확률 | 기준값 | 판정 |
|---|---|---|
| 0.42 | 0.5 | 정상 |
| 0.42 | 0.4 | 폐렴 의심 |

기준을 낮추면 놓치는 환자는 줄지만, 정상인데 의심으로 판정되는 경우가 늘어납니다.

---

## 6. 자주 하는 실수

| 실수 | 결과 |
|---|---|
| 콜론 `:` 누락 | `SyntaxError: expected ':'` |
| `if` 다음 줄 들여쓰기 누락 | `IndentationError: expected an indented block` |
| 같은 블록에서 4칸과 6칸 혼용 | `IndentationError: unexpected indent` |
| `if temp = 38.0:` | `SyntaxError` (비교는 `==`) |
| `else glucose < 126:` | `SyntaxError` (`else`에는 조건 없음) |
| `drug == "aspirin" or "ibuprofen"` | 에러 없이 **항상 참** |
| `complaint in "red_flags"` | 에러 없이 **리스트가 아닌 글자 안에서 찾음** |

마지막 두 개는 에러가 나지 않아 특히 찾기 어렵습니다.

```python
# ❌ "ibuprofen"은 빈 문자열이 아니라서 그 자체로 참
if drug == "aspirin" or "ibuprofen":

# ✅ 방법 1: 비교식을 각각 완성
if drug == "aspirin" or drug == "ibuprofen":

# ✅ 방법 2: in 사용
if drug in ["aspirin", "ibuprofen"]:
```

---

## 7. 실습 정리

### 분류 기준

| 실습 | 기준 (이상) | 입력 → 결과 |
|---|---|---|
| BMI | 25 비만 / 23 비만전단계 / 18.5 정상 / 그 외 저체중 | 23.8 → 비만전단계 |
| eGFR | 90 G1 / 60 G2 / 30 G3 / 15 G4 / 그 외 G5 | 42 → G3 |
| 통증 | 7 심한 통증 / 4 중간 통증 / 1 가벼운 통증 / 그 외 통증 없음 | 0 → 통증 없음 |
| 식후 2시간 혈당 | 200 당뇨병 의심 / 140 내당능장애 / 그 외 정상 | 230 → 당뇨병 의심 |

### 실행 결과 예측 (실습 4-8)

| 문제 | 출력 | 이유 |
|---|---|---|
| Q1 | 끝 | 37.8은 38.0 미만이라 `if` 블록을 건너뜀 |
| Q2 | 당뇨병 의심 | `>=`는 같은 값도 포함하므로 126에서 참 |
| Q3 | C 이상 | `if` 2개를 각각 검사해 첫 번째만 참 |
| Q4 | 없음 | 빈 리스트는 Falsy |

### 종합 실습 1: 응급실 환자 분류

| 등급 | 조건 (위에서부터 먼저 해당하는 것) | 목표 진료 시간 |
|---|---|---|
| 1 (소생) | 의식 없음 또는 SpO2 < 85 | 0분 |
| 2 (긴급) | 위험 증상(흉통, 호흡곤란, 편측마비) 또는 수축기 혈압 < 90 | 10분 |
| 3 (응급) | 체온 ≥ 39.0 또는 맥박 > 120 | 30분 |
| 4 (준응급) | 통증 점수 ≥ 4 | 60분 |
| 5 (비응급) | 그 외 | 120분 |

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

target_minutes = {1: "0분", 2: "10분", 3: "30분", 4: "60분", 5: "120분"}
wait = target_minutes[level]
```

**결과:** 실습 환자는 체온이 39.4라서 **3등급, 30분 이내**입니다. 통증이 7이라 4등급 조건도 만족하지만, 먼저 참이 된 3등급에서 멈춥니다. 그래서 더 위급한 등급을 위에 둡니다.

---

**다음 시간:** 반복문(`while`, `for`)
