# Day 7 요약: 객체지향 프로그래밍 I

> ⭐ 수업 중 메모장과 실습 주석에 직접 적은 내용
> 📌 메모에는 없지만 함께 알아야 할 내용

## 1. 객체란?

- ⭐ **데이터 하나하나를 객체라고 부릅니다.** 숫자, 문자열, 리스트, 딕셔너리도 모두 객체입니다.
- ⭐ **변수는 객체에 붙인 이름표입니다.** 같은 객체를 가리키는 이름표는 `id()` 값이 같습니다.
- ⭐ **객체는 데이터와 기능을 모두 가질 수 있습니다.**
  - 데이터 = **속성**: "어떤 값을 가지고 있나?"
  - 기능 = **메서드**: "어떤 동작을 할 수 있나?"
- 📌 `==`는 값이 같은지, `is`는 같은 객체인지 비교합니다.

```python
a = 10
b = a
print(id(a) == id(b))        # True: 이름표 2개, 객체 1개
print("pneumonia".upper())   # PNEUMONIA: 문자열 객체의 메서드
```

## 2. 클래스란?

- ⭐ **객체를 만들기 위한 설계도입니다.** 어떤 속성을 가지고 어떤 메서드를 할 수 있는지 한곳에 적어 둔 틀입니다.
- ⭐ **객체와 인스턴스는 같은 말입니다.** 📌 "`dog1`은 `Animal`의 인스턴스"처럼 어느 클래스에서 만들어졌는지 강조할 때 인스턴스라고 합니다.
- **동물병원 비유**: 빈 등록 양식이 클래스, 내용을 채운 양식 한 장이 객체입니다. 초코의 나이를 고쳐도 나비의 나이는 그대로입니다.

📌 **클래스가 필요한 이유**

| 관리 방법 | 특징 |
|---|---|
| 변수 | 2마리면 6개, 100마리면 300개로 늘어남 |
| 딕셔너리 + 함수 | 데이터와 기능이 떨어져 있고, `eat(dog1)`처럼 매번 넘겨야 함 |
| 클래스 | 데이터와 기능이 함께 있어 `dog1.eat()`으로 사용 |

## 3. 클래스 정의하기

- ⭐ **클래스 이름은 단어마다 대문자로 시작합니다(PascalCase).** 예: `Animal`, `AnimalManager`, `VaccineRecord`
- 📌 함수와 변수는 `human_age`처럼 snake_case로 씁니다.
- 📌 객체는 클래스 이름 뒤에 괄호를 붙여 만듭니다.

```python
class Animal:
    pass

dog1 = Animal()
cat1 = Animal()
print(dog1 is cat1)   # False: 같은 클래스로 만들었지만 서로 다른 객체
```

## 4. 생성자 `__init__`

⭐ **initialize(초기화하다)의 의미로, 속성의 초기값을 설정하는 메서드입니다.**

```python
class Animal:
    def __init__(self, name, age=1):
        self.name = name
        self.age = age
        self.vaccines = []

dog1 = Animal("초코")               # age는 기본값 1
cat1 = Animal(age=3, name="나비")   # 키워드 인수는 순서가 바뀌어도 됨
```

**생성자의 특징**

1. ⭐ 객체가 생성된 직후 **자동으로 한 번 실행**됩니다.
2. ⭐ **필수 매개변수에 맞게 인수를 전달**해야 합니다. `Animal()`처럼 빠뜨리면 `TypeError`가 납니다.
3. ⭐ **기본값을 줄 수 있고**, 기본값이 있으면 생략해도 됩니다.
4. ⭐ `self.vaccines = []`처럼 **매개변수로 받지 않는 속성**도 만들 수 있습니다.
5. ⭐ **return으로 값을 돌려주지 않습니다.** 📌 `None`이 아닌 값을 반환하면 에러가 납니다.
6. 📌 `__init__` 자체를 생략할 수도 있습니다.

## 5. `self`

- ⭐ **객체가 자신의 정보를 구분해서 관리하도록 도와줍니다.** `dog1`을 만들 때는 `self`가 `dog1`, `cat1`을 만들 때는 `cat1`입니다.
- ⭐ **`self.` 없이 `name = name`으로 쓰면 지역 변수가 되어**, 함수 실행이 끝나면 사라집니다.
- ⭐ **`self`라는 이름은 필수가 아니라 관례입니다.** 📌 이름은 바꿀 수 있어도 첫 번째 매개변수 자리는 필요합니다.
- 📌 호출할 때는 자동으로 전달되므로 `dog1.human_age()`처럼 괄호에 넣지 않습니다.
- 📌 `self.bmi()`처럼 같은 객체의 다른 메서드도 부를 수 있습니다.

| 자주 하는 실수 | 결과 |
|---|---|
| `name = name` | 객체에 저장되지 않음 |
| `def __init__(name):` | 객체를 만들 때 `TypeError` |
| `def _init_(self, name):` | 자동으로 실행되지 않음 |

## 6. 속성의 종류

- ⭐ **클래스 속성**: 클래스 안에 만들고 **객체가 함께 쓰는 값**입니다. 📌 정확한 위치는 메서드 바깥입니다.
- ⭐ **인스턴스 속성**: 주로 `__init__` 안에 만들고 **객체마다 따로 가지는 값**입니다.

```python
class Animal:
    clinic = "새싹 동물병원"   # 클래스 속성
    count = 0

    def __init__(self, name):
        self.name = name       # 인스턴스 속성
        Animal.count += 1      # 객체가 생길 때마다 1 증가
```

⭐ **객체를 통해 값을 바꾸면 그 객체에만 적용됩니다.**

```python
dog1 = Animal("초코")
dog2 = Animal("보리")

Animal.clinic = "새싹 24시 동물병원"   # 클래스 속성 변경
dog1.clinic = "행복 동물병원"          # dog1에만 새 인스턴스 속성 생성

print(dog1.clinic)     # 행복 동물병원
print(dog2.clinic)     # 새싹 24시 동물병원
print(Animal.clinic)   # 새싹 24시 동물병원
```

⭐ **실습 주석**: 객체 3개를 만드는 셀을 한 번 더 실행하면 `count`는 6이 됩니다. 클래스 정의 셀을 다시 실행하면 0으로 초기화됩니다.

## 7. 메서드의 종류

📌 아래 표는 PDF 내용으로 채웠습니다.

| | 인스턴스 메서드 | 클래스 메서드 | 정적 메서드 |
|---|---|---|---|
| 표시 | 없음 | `@classmethod` | `@staticmethod` |
| 첫 매개변수 | `self` | `cls` | 없음 |
| 쓰는 때 | 객체별 데이터가 필요할 때 | 클래스 전체와 관련된 일 | 객체 데이터가 필요 없을 때 |

- ⭐ **데코레이터**: `@`로 시작하며 함수를 감싸서 꾸며 줍니다.
- ⭐ **`isinstance(확인할 값, 자료형)`**: 값이 자료형에 해당하는지 `True`/`False`로 알려 주는 내장 함수입니다.

```python
class Animal:
    count = 0

    def __init__(self, name, age):
        self.name = name
        self.age = age
        Animal.count += 1

    def human_age(self):
        return self.age * 7

    @classmethod
    def total_count(cls):
        return cls.count

    @staticmethod
    def is_valid_age(age):
        return isinstance(age, int) and 0 <= age <= 30

dog1 = Animal("초코", 3)
print(dog1.human_age())             # 21
print(Animal.total_count())         # 1
print(Animal.is_valid_age("세살"))  # False
```

⭐ **실습 주석**: `"세살"`은 `int`가 아니라 `str`이라서 `False`입니다.

## 8. 종합 실습 `Patient`에 쓰인 개념

| 코드 | 복습할 개념 |
|---|---|
| `clinic`, `count = 0` | 클래스 속성 |
| `self.name = name` | 인스턴스 속성 |
| `Patient.count += 1` | 클래스 이름으로 클래스 속성 변경 |
| `self.height_cm / 100` | BMI 계산 전 cm를 m로 변환 |
| `return self.age < 19` | 비교 결과를 바로 `True`/`False`로 반환 |
| `self.bmi()` | 같은 객체의 다른 메서드 호출 |

## ✅ 스스로 확인해 보기

1. `name = name`이라고 쓰면 왜 객체에 이름이 남지 않을까요?
2. `dog1.clinic`을 바꿔도 `dog2.clinic`이 그대로인 이유는 무엇일까요?
3. `total_count()`는 왜 `self` 대신 `cls`를 받을까요?
