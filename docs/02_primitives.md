# 기본 데이터 자료형

Verse 의 기본 자료형은 숫자 자료형인 `int`, `float`, `rational` ; boolean 값인 `logic` ; 문자를 위한 `char`, `char32`, `string` 이 있습니다. 그리고 계층 구조에서 특별한 역할을 수행하는 두 자료형이 있습니다. 하나는 모든 자료형의 supertype 인 `any` 이고, 다른 하나는 주어지는 값이 무엇이든 다 폐기하는 `void` 입니다.

## Intrinsics[^Intrinsics]

평범한 Verse 코드로 보이는 것들 중 몇몇은 사실 Verse 로 쓰여진게 아닙니다. *Intrinsic functions* 는 컴파일러가 합성하는 operations 입니다. operators 나 container indexing, 또는 `Abs`, `Floor`, `Ceil` 과 같은 function 들이 여기 속합니다. 이것들은 runtime internals[^RuntimeInternals] 에 접근해야 하기 때문에 Verse 로 쓰일 수 없습니다. 그리고 컴파일러가 이들 각각을 이름으로 인식하기 때문에 call 을 최적화 할 수 있습니다. [Runtime API Reference](api/verse_runtime_api.html) 에서 이들의 목록이 나열된 것을 보실 수 있고, 엔진이 C++ 로 구현하는 runtime 구성요소도 함께 보실 수 있습니다.

대부분의 intrinsic functions 는 *first-class value[^FirstClassValue] 로 참조할 수 없습니다*. 이는 그것들을 직접적으로 call 할 수는 있지만, variables 내부에 저장하거나 function 의 arguments 로서 전달될 수는 없다는 것을 의미합니다 :

<!--versetest
assert_semantic_error(3502):
    F := Abs
-->
<!-- 01 -->
```verse
Result := Abs(-42)  # 42 를 return 합니다

# 유효하지 않음 : Calling 없이 참조할 수 없습니다
# F := Abs  # 오류
# 유효하지 않음 : Parameter 로 전달할 수 없습니다
# ApplyFunction(Abs, -42)  # 오류
```

이와 같은 제한이 있는 이유는 intrinsics 가 종종 표준 function 모델에 맞지 않는 특별한 calling 규칙이나 최적화를 필요로 하기 때문입니다. 만약 intrinsic functions 를 전달해야 할 필요가 있는 경우에는 일반적인 function 이나 nested function[^NestedFunction] 으로 그것을 감싸야 합니다.

## Integers[^Integers]

`int` 자료형은 integer, 즉 소수점 자리가 없는 값을 나타냅니다. 하나의 `int` 에는 양수, 음수, 0 을 담을 수 있습니다. 런타임 중의 integers 는 임의의 정밀도를 가지며, 어떠한 고정 크기를 초과해서 커질 수 있습니다. 하지만, integer *literals* 는 반드시 64-bit 의 부호화된 범위(`-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`) 내에 들어와야 합니다. 64-bit 의 범위를 넘는 integers 는 제한된 지원만 받을 수 있습니다. (예를 들어, 이들은 string interpolation[^StringInterpolation] 에 사용될 수 없고, persisted[^Persisted] 로서도 사용될 수 없습니다)

코드 내에서는 literals[^Literals] 로 `int` 값을 쓸 수 있습니다.

<!--versetest-->
<!-- 02 -->
```verse
A :int= -42                    # 평범한 숫자
#B := 42424242424242424242424242424242424242424242424242 # 딱 봐도 낯선 무서운 숫자...
                               # ... 계산될 수는 있지만 literals 로 쓰일 수는 없습니다

AnswerToTheQuestion :int= 42   # 변하지 않는 variable
CoinsPerQuiver :int= 100       # 화살통 한 통의 가격은 동전 100 개 입니다
ArrowsPerQuiver :int= 15       # 화살통 한 통에는 화실이 15 개 들어 있습니다

# 변할 수 있는 variables (var 와 set 에 대한 자세한 내용은 Mutability 챕터를 확인하세요)
var Coins :int= 225           # 이 플레이어는 지금 225 개의 동전을 가지고 있습니다
var Arrows :int= 3            # 이 플레이어는 지금 3 개의 화살을 가지고 있습니다
var TotalPurchases :int= 0    # 총 구매량을 추적합니다
```

integers 로는 네 종류의 기본 계산을 할 수 있습니다. `+` 는 덧셈을, `-` 는 뺄셈을, `*` 는 곱셈을, `/` 는 나눗셈을 합니다.

<!--versetest
MyInt:int=10
MyHugeInt:int=1010100101
-->
<!-- 03 -->
```verse
var C :int= (-MyInt + MyHugeInt - 2) * 3   # 산수
set C += 1                                 # set C = C + 1 와 같습니다
set C *= 2                                 # set C = C * 2 와 같습니다
```

integers 에서, `/` operator 는 실패할 수 있습니다. 그리고 성공한 경우에 그 결과는 `rational` 자료형을 갖습니다.

### Overflow[^Overflow] 와 VM[^VM] 차이점

`int` 는 VM 마다 64-bit 범위의 끝 부분에서 작동하는 방식이 다릅니다 :

- **VerseVM[^VerseVM]** 은 임의의 정확도를 사용합니다. 64 bit 를 초과하는 산수는 단지 더 큰 값을 생성합니다.
- **BPVM[^BPVM]** 은 64-bit integers 를 쓰고, overflow 발생 시 런타임 에러(`MathIntrinsicCallFailure`)를 발생 시킵니다. 이 때, 대상이 되는 overflow 는 `+=` 나 `*=` 에 의해 발생한 것 뿐만 아니라, 범위 내 최소 값에 대한 unary negation[^UnaryNegation] 에 발생한 경우, bit 단위 연산을 수행하는 intrinsics 에 의해 발생한 경우를 가리지 않습니다.

따라서, 두 VM 환경에서 동일하게 작동되어야 하는 코드의 경우, 반드시 부호화된 64-bit 의 범위 내에 있어야 합니다.

## Rationals[^Rationals]

`rational` 자료형은 integers 의 비율로서의 분수를 말합니다. `int` 나 `float` 와는 달리, `rational` literal 은 직접적으로는 작성할 수 없습니다. 대신, operator `/` 를 사용하는 integer 의 나눗셈이 rationals 를 만듭니다.

<!--versetest-->
<!-- 04 -->
```verse
X := 7 / 3    # X 는 rational 자료형을 갖게 되고, 정확히 7÷3 을 표현합니다
```

Rationals 는 소수점 숫자에서의 정밀 손실이 없는 *정확한 산수* 를 제공합니다. 따라서 정확한 분수 계산이 필요한 게임 로직에 사용하기 좋습니다. (자원 분배, 턴제 시스템, 확률 계산 등)

`/` 로 나뉜 integer 는 rational 값을 만듭니다. 0 으로 나뉘면 실패합니다 :

<!--versetest-->
<!-- 05 -->
```verse
Half := 5 / 2           # rational: 정확히 5/2
Third := 10 / 3         # rational: 정확히 10/3
Quarter := 1 / 4        # rational: 정확히 1/4

if (not (1 / 0)):
    # 0으로 나뉘면 실패합니다
```

Rationals 는 동등성 비교시 자동적으로 lowest terms[^LowestTerms] 로 변환됩니다 :

<!--versetest-->
<!-- 06 -->
```verse
# 아래의 모든 값은 같습니다 - 즉, 5/2 로 변환됩니다
(5 / 2) = (10 / 4)      # 참
(5 / 2) = (15 / 6)      # 참
(10 / 4) = (15 / 6)     # 참
```

이 정규화는 각각의 값이 어떻게 형성 되었는지와 무관하게, 수학적으로 동등한 rationals 를 비교하면 그 값들이 서로 동등한 값으로써 비교 되도록 보장합니다.

음의 기호는 분자에 맞춰지도록 정규화 됩니다.

<!--versetest-->
<!-- 07 -->
```verse
(1 / -3) = (-1 / 3)     # 참: 음의 기호가 분자로 옮겨 갑니다
(-1 / -3) = (1 / 3)     # 참: 분자와 분모 모두에 음의 기호가 있으면 양의 기호로 바뀝니다
```

이와 같은 표준 양식은 동등성 검사를 간결하게 하고, 일관된 방식으로 작동되도록 보장합니다.

중요한 특징 : *`int` 는 `rational` 의 subtype 입니다.* 이것은 rational 이 쓰여야 되는 곳이라면 그곳이 어디든 integer 도 쓰일 수 있다는 의미입니다 :

<!--versetest-->
<!-- 08 -->
```verse
ProcessRational(X:rational):rational = X

# integer 를 직접적으로 보낼 수 있습니다
ProcessRational(5) = 5/1     # 5 는 암묵적으로 5/1 (rational) 입니다
ProcessRational(0) = 0/1     # 0 은 암묵적으로 0/1 (rational) 입니다
```

하지만, int 가 기대되는 곳에 rational 을 return 할 수는 *없습니다* - 그것은 narrowing conversion[^NarrowingConversion] 이 되기 때문입니다 :

<!--versetest
assert_semantic_error(3510):
    BadFunction(X:rational):int = X
<#
-->
<!-- 09 -->
```verse
BadFunction(X:rational):int = X  # 오류
```
<!-- #> -->

나머지가 없는 rationals 는 그 등가물의 integer 와 동등합니다 :

<!--versetest-->
<!-- 10 -->
```verse
(2 / 1) = 2             # 참
2 = (2 / 1)             # 참
(4 / 2) = 2             # 참 : 4/2 가 2/1 로 줄어들므로, 2 와 같습니다
(9 / 3) = 3             # 참 : 9/3 가 3/1 로 줄어들므로, 3 과 같습니다
```

이로 인해 계산에서 integer 와 rational 값을 원활하게 섞어 쓸 수 있습니다.

다음의 두 function 들이 rationals 를 integers 로 변환합니다 : `Floor` 는 내림을 하고, `Ceil` 은 올림을 합니다. 

<!--versetest-->
<!-- 11 -->
```verse
# 양수 rationals
Floor(5 / 2)= 2         # 2.5 → 2 (내림)
Ceil(5 / 2) = 3         # 2.5 → 3 (올림)

# 음수 rationals - 방향을 잘 보세요!
Floor((-5) / 2) = -3    # -2.5 → -3 (음의 방향으로 가까운 정수)
Ceil((-5) / 2) = -2     # -2.5 → -2 (양의 방향으로 가까운 정수)

# 분모가 음수인 경우
Floor(5 / -2) = -3      # (-5)/2 와 같습니다
Ceil(5 / -2) = -2       # (-5)/2 와 같습니다

# 분자와 분모 모두 음수인 경우
Floor((-5) / -2) = 2    # 2.5 → 2
Ceil((-5) / -2) = 3     # 2.5 → 3
```

내림은 버림이 *아닙니다* : 이 둘은 양수에서는 결과가 같지만, 음수에서는 결과가 다릅니다. rational 을 인수로 받는 경우, Floor 와 Ceil 은 모두 실패할 수 없습니다. 하지만 `float` 를 인자로 받는 경우에는 `<decides>` 지정자가 붙으면서 실패할 수 있는 수식이 됩니다.

`Floor` 또는 `Ceil` 을 integer 에 상당하는 rational (정수로 딱 떨어지는 값) 에 적용하면, 그것은 integer 를 return 합니다 :

<!--versetest-->
<!-- 12 -->
```verse
# Integer 에 상당하는 rationals
PositiveRational:rational = 5
NegativeRational:rational = -5

Floor(PositiveRational) = 5   # integer 5 를 return 합니다
Ceil(PositiveRational) = 5    # integer 5 를 return 합니다
Floor(NegativeRational) = -5  # integer -5 를 return 합니다
Ceil(NegativeRational) = -5   # integer -5 를 return 합니다

# Integers 로 딱 떨어지는 rationals 에도 작동합니다.
Floor(10 / 2) = 5             # 10/2 = 5/1, 5 를 return 합니다
Ceil(10 / 2) = 5              # 10/2 = 5/1, 5 를 return 합니다
```

Rationals 는 파라미터로 쓰이거나 return 되는 자료형으로 쓰일 수 있습니다 :

<!--versetest-->
<!-- 13 -->
```verse
# rational 을 return 하는 Function
Half(X:int)<computes><decides>:rational = X / 2

# 위 function 의 결과를 파라미터로 사용하는 코드
if (Result := Half[7]):
    Floor(Result) = 3   # 7/2 = 3.5 이므로, Floor 는 3 을 반환합니다
    Ceil(Result) = 4    # 7/2 = 3.5 이므로, Ceil 은 4 를 반환합니다
```

`int` 는 `rational` 의 subtype 이므로, 이 두 자료형들에 의해서만 어떠한 함수를 overload[^Overload] 할 수는 *없습니다*. `rational` 이 `int` 도 받을 수 있기 때문에, `int` 를 전달하는 코드에서 `int` 를 매개변수로 받는 함수와 `rational` 을 매개변수로 받는 함수 중 어떤 것을 호출해야 할지 모호해지고, 이를 원인으로 하는 오류가 발생하기 때문입니다 :

<!--versetest
assert_semantic_error(3532):
    ProcessValue(X:int):void = {}
    ProcessValue(X:rational):void = {}
<#
-->
<!-- 14 -->
```verse
ProcessValue(X:int):void = {}
ProcessValue(X:rational):void = {}  # 오류!
```
<!-- #> -->

컴파일러는 `int` 를 `rational` 보다 더 구체적인 것으로 인식하므로, signature[^Signature] 가 모호해집니다.

Rationals 는 자원 분배와 공평한 계산이 필요한 경우에 장점을 갖습니다 :

<!--versetest-->
<!-- 15 -->
```verse
# 공평한 자원 분배
DistributeResources(TotalGold:int, NumPlayers:int)<decides>:int =
    GoldPerPlayer := TotalGold / NumPlayers
    Floor(GoldPerPlayer)  # 정수 갯수로 떨어지는 금화 조각으로 변환됩니다 (0 개 일 수도 있음)

# 금화가 충분하지 않을 때 실패 처리를 하기 위해, > 0 인지 확인합니다.
DistributeResourcesOrFail(TotalGold:int, NumPlayers:int)<decides>:int =
    GoldPerPlayer := TotalGold / NumPlayers
    Floor(GoldPerPlayer) > 0  # 각 플레이어들이 0 개를 갖게 되면 실패 처리됩니다

# 아이템 구매 가능 여부 계산
Coins:int = 225
CoinsPerQuiver:int = 100
ArrowsPerQuiver:int = 15

if (NumberOfQuivers := Floor(Coins / CoinsPerQuiver)):
    TotalArrows:int = NumberOfQuivers * ArrowsPerQuiver
    # 플레이어는 2 개의 화살통(=30 개의 화살)을 구매할 수 있습니다
```

## Floats

`float` 자료형은 정수가 아닌 숫자 값 전체를 표시합니다. 이는 `1.0`, `-50.5`, `3.14159` 등 큰 값과 정확한 분수를 표현할 수 있습니다. float 는 IEEE 의 64 비트 float 을 말하는데, 이는 `[-2^1024 + 1, … , 0, … , 2^1024 - 1]` 범위의 소수점 있는 양수 및 음수 값, 그리고 `NaN` (Not a Number, 숫자가 아님) 값을 담을 수 있다는 의미입니다. 다만, 그 구현 방식은 아래의 면에서 IEEE 의 표준 방식과 다릅니다 :

- 하나의 `NaN` 값만을 갖습니다.
- `NaN` 값은 그 자신의 값과 동등한 값으로 해석됩니다.
- 모든 숫자는 그 자신의 값과 동등한 값으로 해석됩니다.
- `0` 은 음수가 될 수 없습니다.

작성자는 작성하는 코드 안에 float 값을 literals 로 포함할 수 있습니다 :

<!--versetest-->
<!-- 16 -->
```verse
A:float = 1.0
B := 2.14
MaxHealth : float = 100.0

var C:float = A + B
C = 3.14              # 성공
set C -= 3.14
C = 0.0               # 성공
# C = 0              # 컴파일 에러; 위에 C 의 자료형을 `float` 로 선언했는데, 0 은 `float` literal 이 아니기 때문입니다. (0 은 `int` literal 입니다.)
```

floats 는 네 가지 기본 산수에 쓸 수 있습니다 : `+` 로 덧셈을, `-` 로 뺄셈을, `*` 로 곱셈을, `/` 로 나눗셈을 할 수 있습니다. 또, 이 네 가지 기본 산수를 수행하면서 변수 값을 업데이트 하는 조합된 operators 도 있습니다 :

<!--versetest-->
<!-- 17 -->
```verse
var CurrentHealth : float = 100.0
set CurrentHealth /= 2.0    # CurrentHealth 값을 반으로 나누고 업데이트 합니다
set CurrentHealth += 10.0   # CurrentHealth 값에 10 을 더하고 업데이트 합니다
set CurrentHealth *= 1.5    # CurrentHealth 값에 1.5 를 곱하고 업데이트 합니다
```

### 특수한 Float 값들

Float 는 IEEE 754 semantics 를 따르며, 여기에는 무한과 숫자가 아닌(NaN) 데이터에 대한 특수한 값이 포함됩니다.

<!--versetest-->
<!-- 18 -->
```verse
# 0 으로 나뉜 값에 의한 무한
PosInf := 1.0 / 0.0
NegInf := -1.0 / 0.0

# 유효하지 않은 operations 에 의한 NaN
NaNFromZeroDiv := 0.0 / 0.0
NaNFromSqrt := Sqrt(-1.0)
NaNFromInfDiv := PosInf / PosInf

# NaN 값은 연산을 통해 전달 됩니다
Result := NaNFromZeroDiv + 100.0  # Result 는 NaN 입니다
Product := NaNFromSqrt * 2.0      # Product 는 NaN 입니다
```

0 으로 나뉜 수는 실패로 처리되지 않고, `inf` 또는 `-inf` 를 생성합니다. `0.0 / 0.0`, `Sqrt(-1.0)`, 또는 `Inf - Inf` 와 같이 유효하지 않은 연산은 NaN 값을 생성합니다. NaN 이 포함된 수학적 연산은 그 NaN 값을 결과에 전달합니다. 표준 IEEE 754 와 달리, Verse 에서의 NaN 은 그 자신과 비교되면 동등한 값으로 취급됩니다. (역자 주 - 표준 IEEE 754 에서, NaN == NaN 은 False, NaN != NaN 은 True 로 읽힙니다. 이와 반대로, Verse 에서는 NaN == NaN 이 Ture, NaN != NaN 이 False 로 읽힙니다.)

`int` 를 `float` 로 변환하려면, `MyFloat:=MyInt*1.0` 처럼 기존에 가지고 있던 값에 `1.0` 을 곱하면 됩니다.

## 수학적 Functions

수학적 function 들은 intrinsics 입니다. The [Runtime API Reference](api/verse_runtime_api.html) 에는 모든 수학적 function 들이 그들의 signature, effects 와 함께 나열되어 있고, domain[^Domain] 의 경계에서 그들이 어떻게 작동하는지도 함께 기록되어 있습니다; 이 섹션에서는 사람들이 자주 혼동하는 작동 방식에 대해 명확히 다룹니다.

`Abs`, `Min` 그리고 `Max` 는 `int` 와 `float` 모두에 쓸 수 있습니다. floats 의 경우, `NaN` 은 '비교 구문을 적용할 수 없는' 값으로 간주되지 않고, 다른 값들과 마찬가지로 '처리할 수 있는' 값으로 간주하는 Verse 의 규칙을 따릅니다. 그렇기 때문에 Verse 에서 `NaN` 은 무시되지 않고, `Min` 과 `Max` 로부터 다른 식으로 전달 됩니다 :

<!--versetest-->
<!-- 19 -->
```verse
Abs(5) = 5
Abs(-5) = 5
Abs(3.14) = 3.14

# 비교 구문에서 Nan 값이 전달됩니다
Max(NaN, 5.0) = NaN
Min(NaN, 5.0) = NaN

# 무한대 값이 상식적으로 기대되는 대로 처리됩니다
Max(Inf, 100.0) = Inf
Min(-Inf, 100.0) = -Inf
```

`Ceil`, `Floor`, `Round`, `Int` 는 `float` 를 `int` 로 변경합니다. 그리고 이들 네 수식은 실패할 수 있습니다 : 유한하지 않은 argument 는 반올림할 정수가 없으므로 대괄호와 함께 쓰입니다. `Round` 는 0 에서 멀어지는 방향으로 일관되게 반올림 하는 대신, break ties to even[^BreakTiesToEven] 방식을 채택합니다. 따라서, 반올림이 반복 적용된 값이라도 그 결과가 큰 값 쪽으로 치우치지 않습니다 :

<!--versetest-->
<!-- 20 -->
```verse
Round[1.5] = 2     # 동률이므로 짝수 2 로 계산됩니다
Round[2.5] = 2     # 동률이므로 짝수 2 로 계산됩니다
Round[-1.5] = -2   # 동률이므로 짝수 -2 로 계산됩니다
Round[0.5] = 0     # 동률이므로 짝수 0 으로 계산됩니다

Round[1.4] = 1     # 동률이 아니므로 1 로 계산됩니다
Round[1.6] = 2     # 동률이 아니므로 2 로 계산됩니다
```

나머지 소수점 function 들은 결코 실패하지 않습니다. 수학자들의 관점에서 답이 존재하지 않는다고 판단할 법한 지점에서도, `NaN` 또는 무한을 반환한 뒤 계산을 이어나갑니다 : 

<!--versetest-->
<!-- 21 -->
```verse
Sqrt(4.0) = 2.0
Sqrt(-1.0) = NaN   # 음수 입력값에 대한 실수 루트 결과값은 존재하지 않습니다
Sqrt(Inf) = Inf

Pow(2.0, 3.0) = 8.0     # 제곱근(밑, 지수)
Pow(4.0, 0.5) = 2.0     # 루트 2
Pow(2.0, -1.0) = 0.5    # 역수
Pow(0.0, 0.0) = 1.0     # 0 의 0 제곱은 관례에 따라 1 입니다
Pow(NaN, 0.0) = 1.0     # 어떤 값의 0 제곱은 언제나 1 입니다
Pow(1.0, NaN) = 1.0     # 1은 어떤 값으로 제곱하든 1 입니다

Exp(0.0) = 1.0          # Exp() 는 밑을 자연상수 e (약 2.71828) 로 하는 지수 함수 입니다. 즉, e 의 0 제곱 = 1
Exp(-Inf) = 0.0
Ln(1.0) = 0.0           # Ln() 은 밑을 자연상수 e (약 2.71828) 로 하는 자연로그 함수 입니다. 즉, 수식에서 e 를 넘기면, 1 = e 의 0 제곱
Ln(Exp(1.0)) = 1.0      # Ln(e) = 1
Ln(0.0) = -Inf
Ln(-1.0) = NaN

Log(10.0, 100.0) = 2.0  # log₁₀(100); 밑이 함수의 첫번째 변수가 됩니다
Log(2.0, 8.0) = 3.0     # log₂(8) 를 나타냅니다
```

삼각함수는 radian 단로 작동하고, `PiFloat` 은 π 자체는 아니지만 π 에 가장 가까 `float` 값입니다. 이 구분은 시작적으로 명확하게 드러나는데, 수학적 계산 방식으로 정확히 0 이 되어야 하는 각도도 단지 0 에 가깝게 계산되기 때문입니다.

<!--versetest-->
<!-- 22 -->
```verse
Sin(0.0) = 0.0
Sin(PiFloat / 2.0) = 1.0
Cos(0.0) = 1.0
Cos(PiFloat) = -1.0

Sin(NaN) = NaN
Sin(Inf) = NaN          # 의미있는 각도가 아닙니다

# PiFloat 은 π 가 아니기 때문에, 아래의 값들도 0 에 가까울 뿐 0 이 아닙니다
Sin(PiFloat) > 0.0 and Sin(PiFloat) < 0.000001
Cos(PiFloat / 2.0) > 0.0 and Cos(PiFloat / 2.0) < 0.000001

# ArcSin, ArcCos, ArcTan 의 역삼각함수들은 다음의 범위에서 각도를 결과로 반환합니다 :
# ArcSin 과 ArcTan 은 [-π/2, π/2] 의 범위
# ArcCos 은 [0, π] 의 범위
ArcSin(1.0) = PiFloat / 2.0
ArcCos(-1.0) = PiFloat
ArcTan(1.0) = PiFloat / 4.0
```

`ArcSin` 과 `ArcCos` 이 `[-1, 1]` 의 범위 밖에서도 실패하지 않고, 그렇다고 `NaN` 을 반환하지도 않는다는 사실에 주의 하십시오. 범위를 벗어나는 경우 clamp 되므로, `ArcSin(2.0)` 은 단순히 π/2 를 반환하게 됩니다. 엔진은 이와 같은 작동 방식을 오류로 표시하지 않으므로, 부적절한 입력값이 표시되도록 하려면 적절한 범위 내의 argument 를 사용했는지 코드의 작성자가 스스로 체크 해야합니다.

`IsFinite` 는 이와 같은 상황에서 보완 장치로 쓸 수 있습니다. 이는 `Inf`, `-Inf`, `Nan` 에 대해서는 모두 실패로 처리하고, 그 외의 경우에는 결과값 자체를 성공으로 처리하므로, 전체 계산 과정에서 값이 유지될 수 있게 해줍니다.

<!--versetest

assert:
    (5.0).IsFinite[]
    (-100.0).IsFinite[]
    not (Inf).IsFinite[]
    not (-Inf).IsFinite[]
    not (NaN).IsFinite[]
    (15.16).IsFinite[] = 15.16
    SafeDivide[10.0, 4.0] = 2.5
    not SafeDivide[10.0, 0.0]
SafeDivide(X:float, Y:float)<computes><decides>:float =
    X.IsFinite[] and Y.IsFinite[]
    Result := X / Y
    Result.IsFinite[]
    Result
<#
-->
<!-- 23 -->
```verse
(5.0).IsFinite[]      # 성공
(-100.0).IsFinite[]   # 성공

(Inf).IsFinite[]  # 실패
(NaN).IsFinite[]  # 실패

# 원래 값을 반환하며 성공하므로, 다른 표현식 안에서 직접 사용할 수 있습니다.
(15.16).IsFinite[] = 15.16

# 유효성 검사 : Inf 또는 NaN 을 반환하지 않고 그냥 실패로 처리됩니다
SafeDivide(X:float, Y:float)<computes><decides>:float =
    X.IsFinite[] and Y.IsFinite[]
    Result := X / Y
    Result.IsFinite[]
    Result
```
<!-- #> -->

마지막으로, named constants[^NamedConstants]는 다음과 같습니다 :

<!--NoCompile-->
<!-- 24 -->
```verse
PiFloat # 3.14159265358979323846...
Inf     # 양의 무한
-Inf    # 음의 무한
NaN     # 숫자가 아님 (Not a Number)
```

## Booleans

`logic` 자료형은 `true` 와 `false` 의 Boolean 값을 나타냅니다.

<!--versetest-->
<!-- 25 -->
```verse
A:logic = true
B := false

# A = B          # 실패
A?                # 성공
# B?             # 실패

true?             # 성공
# false?         # 실패
```

`logic` 자료형은 쿼리 연산과 비교 연산만 지원합니다. 쿼리 표현식은 쿼리 연산자 `?` 를 사용하여 논리값이 사실인지 확인하고, 논리 값이 `false` 인 경우에는 실패로 처리됩니다. 비교 연산에서 두 논리값이 같은지 테스트 하려면 실패할 수 있는 연산자인 `=` 를 사용하고, 두 논리값이 서로 다른지 확인하려면 `<>` 연산자를 사용하면 됩니다.

많은 프로그래밍 언어들이 연산 성공과 실패에 대한 신호를 표시하기 위해 `logic` 과 같은 자료형을 관용적으로 씁니다. Verse 에서는 가능하다면 `logic` 과 같은 자료형을 쓰지 않고 성공과 실패 그 자체를 씁니다. 조건문은 guard[^Guard] 가 성공한 경우에만 `then` 분기를 실행합니다 :

<!--versetest
ShowTargetLockedIcon():void={}
TargetLocked:?int = option{42}
-->
<!-- 26 -->
```verse
if (TargetLocked?):
    ShowTargetLockedIcon()
```

`<decides>` 효과를 갖는 표현식 연산 결과가 성공인 경우 `true` 로, 실패인 경우 `false` 로 변형하기 위해 `logic{ exp }` 를 씁니다 :

<!--versetest
F()<decides>:void=
    GotIt := logic{5 > 3}
    GotIt?
<#
-->
<!-- 27 -->
```verse
GotIt := logic{5 > 3}    # 비교 결과가 성공이므로, GotIt 은 참 입니다
GotIt?                   # 그러므로 이 결과도 성공입니다
GotIt = false            # 그리고 이 식은 실패입니다
not GotIt?               # 그리고 이 식도 실패입니다
```
<!-- #> -->

## 문자와 문자열

텍스트는 문자(characters)와 문자열(strings)로 표현됩니다. `char` 은 전체 Unicode code point[^CodePoint]가 아니라, 단일 **UTF-8 code unit** 입니다. 그러므로 문자열은 문자의 배열이고, `[]char` 처럼 쓰입니다. 편의성을 위해서, Verse 는 `[]char` 자료형에 대한 별칭으로 `string` 을 제공합니다 :

<!--versetest-->
<!-- 28 -->
```verse
MyName :string = "Joseph"
MyAlterEgo := "José"
```

Verse 는 문자 인코딩 체계로 UTF-8 을 씁니다. UTF-8 의 각 code unit 은 1 바이트 입니다. 1 개의 Unicode code point 는 1 ~ 4 개의 code unit 을 필요로 합니다. 값이 작은 code point 들은 더 적은 바이트만으로 표현할 수 있지만, 값이 큰 code point 들은 더 많은 바이트들을 필요로 합니다.

예를 들어 :

- `"a"` 를 쓰려면 1 바이트가 필요하고 (`{0o61}`),
- `"á"` 를 쓰려면 2 바이트가 필요하고 (`{0oC3}{0oA1}`),
- `"🐈"` (고양이 이모지) 를 쓰려면 4 바이트가 필요합니다 (`{0u1f408}`).

그러므로, 문자열은 code unit 들의 연속적 배열이고, 추상적 개념인 Unicode 문자들의 연속적 배열이 아닙니다.

문자열이 `char` 의 배열이기 때문에, `[]` 를 이용해서 그 배열의 구성요소를 열람 할 수 있습니다. 열람은 `<decides>` 효과를 가져서, 열람이 유효하면 성공 처리되고, 유효하지 않으면 실패 처리됩니다.

<!--versetest
MyName:string="J"
-->
<!-- 29 -->
```verse
TheLetterJ := MyName[0]     # 성공
TheLetterJ = 'J'            # 성공
# MyName[100]               # 실패
```

문자열의 길이는 그 안에 포함된 UTF-8 의 code unit 수와 같고, `.Length` 를 써서 여기에 접근할 수 있습니다. 이 값이 *Unicode 문자 갯수와 일치하지 않는다는 점*에 주의하세요 :

<!--versetest-->
<!-- 30 -->
```verse
"José".Length = 5           # 성공; 5 개의 UTF-8 code units 이 쓰였습니다
"Jose".Length = 4           # 성공; 4 개의 UTF-8 code units 이 쓰였습니다
```

`string` 이 `[]char` 와 같기 때문에, `var` 로 선언된 문자열은 변형이 가능합니다 :

<!--versetest-->
<!-- 31 -->
```verse
var OuterSpaceFriend :string = "Glorblex"
set OuterSpaceFriend[0] = 'F'
```

문자열은 `+` operator 를 써서 서로 이어 붙일 수 있습니다 :

<!--versetest
MyName:string="Joe"
MyAlterEgo:string="Jak"
-->
<!-- 32 -->
```verse
MyAttemptAtFormatting := "My name is " + MyName + " but my alter ego is " + MyAlterEgo + "."
```

Verse 는 가독성을 높이기 위해 string interpolation 기능도 지원합니다 :

<!--versetest
MyName:string="3"
MyAlterEgo:string="asdsa"
-->
<!-- 33 -->
```verse
Formatting := "My name is {MyName} but my alter ego is {MyAlterEgo}."
```

Interpolation 은 범위 내에 `ToString()` function 을 갖추고 있는 어떤 값에 대해서도 잘 작동합니다.

문자를 문자 그대로 입력하려면 따옴표로 감싸는 방식으로 쓰면 됩니다. 이렇게 쓴 경우의 자료형은 그 문자가 ASCII 범위(`U+0000`–`U+007F`)에 들어가는지 아닌지에 따라 달라집니다 :

- `'e'` 는 `char` 자료형이 되고,
- `'é'` 는 `char32` 자료형이 됩니다.

<!--versetest-->
<!-- 34 -->
```verse
A :char = 'e'                       # 정상
B :char32 = 'é'                     # 정상
# C :char = 'é'                     # 에러 : 'é' 의 자료형은 char32 입니다
# D :char32 = 'e'                   # 에러 : 'e' 의 자료형은 char 입니다
```

문자 literals 는 숫자 escape sequences[^EscapeSequences] 로도 표현할 수 있습니다 :

<!--versetest-->
<!-- 35 -->
```verse
E :char = 0o65                      # 정상; 'e' 와 같습니다
F :char32 = 0u00E9                  # 정상; 'é' 와 같습니다
```

- `char` 는 UTF-8 code unit 1 단위를 말합니다 (1 byte, `0oXX`).
- `char32` 는 Unicode code point 1 단위 전체를 말합니다 (`0uXXXXX`).

16진수 표기법 :

- `char` 에는 `0oXX` 를 씁니다 : 16 진수 숫자 2 개 (0o00 to 0off)
- `char32` 에는 `0uXXXXX` 를 씁니다: 최대 16 진수 숫자 6 개 (0u00000 to 0u10ffff)

다른 언어들과 달리, Verse 는 문자와 숫자(정수) 사이의 암묵적 변환을 허용하지 않습니다.

**문자 escape sequences** 는 문자와 문자열 literals 모두에 대해 작동합니다 :

| Escape | Meaning | Codepoint |
|--------|---------|-----------|
| `\t` | Tab | U+0009 |
| `\n` | Newline | U+000A |
| `\r` | Carriage return | U+000D |
| `\"` | Double quote | U+0022 |
| `\'` | Single quote | U+0027 |
| `\\` | Backslash | U+005C |
| `\{` | Left brace | U+007B |
| `\}` | Right brace | U+007D |
| `\<` | Less than | U+003C |
| `\>` | Greater than | U+003E |
| `\&` | Ampersand | U+0026 |
| `\#` | Hash/pound | U+0023 |
| `\~` | Tilde | U+007E |

Examples:

<!--versetest-->
<!-- 36 -->
```verse
Tab := '\t'
Newline := '\n'
Quote := '\"'
Brace := '\{'
```

문자열은 실패할 수 있는 operator 인 `=` (동등함) 과 `<>` (상이함) 을 써서 비교할 수 있습니다. 비교구문은 code point 단위로 작동하고, 대소문자를 구분합니다. 동등성은 code unit 의 나열이 실제로 같은가에 달려있고, 시각적으로 드러나는 모습에 달려있지 않습니다. Unicode 는 같은 문자에 대해서 복수의 암호화를 수행할 수 있습니다. 예를 들어, `"é"` 는 하나의 code point 인 `{0u00E9}` 로도 표현될 수 있고, `"e"` (`{0u0065}`) 와 combining accent(문자 e 위에 표시되는 점) 인 (`{0u0301}`) 를 결합해서 두개의 연속된 code point 들로 표현될 수도 있습니다. 이 두 문자열은 보기에는 서로 같은 것으로 보이지만, Verse 에서는 서로 동등하지 않습니다.

플레이어가 올바른 아이템을 선택했는지 확인하기 :

<!--versetest-->
<!-- 37 -->
```verse
ExpectedItemInternalName :string = "RedPotion"
SelectedItemInternalName :string = "BluePotion"

if (SelectedItemInternalName = ExpectedItemInternalName):
    true
else:
    false
```

타이머 값 앞에 0 을 추가하기:

<!--versetest-->
<!-- 38 -->
```verse
SecondsLeft :int = 30
SecondsString :string = ToString(SecondsLeft)    # int 를 string 으로 변환

var Combined :string = "Time Remaining: "
if (SecondsString.Length > 2):
    set Combined += "99"               # 최대값으로 고정
else if (SecondsString.Length < 2):
    set Combined += "0{SecondsString}" # 앞자리에 0 을 추가하기
else:
    set Combined += SecondsString
```

단순한 변수들 뿐 아니라, 복잡한 표현식들도 문자열 보간에 쓸 수 있습니다 :

<!--versetest
Format(D:float, ?Decimals:int):string=""
-->
<!-- 39 -->
```verse
# 표현식 보간
Age := 30
Message := "Next year: {Age + 1}"

# Named arguments(명명된 인수)를 사용한 함수 호출
Distance := 5.5
Formatted := "Distance: {Format(Distance, ?Decimals:=2)}"
```

문자열은 중괄호를 써서 여러 줄에 걸쳐 이어 쓸 수 있습니다

<!--versetest-->
<!-- 40 -->
```verse
LongMessage := "This is a multi-line {
}string that continues across {
}multiple lines."

# 공백에 주의하세요 :
AnotherMessage := "This is another {
}  multi-line message with     {
    # 이 주석은 무시됩니다
}    many spaces."
```

비어있는 보간기호 `{}` 은 무시되므로, 내용 추가 없이 줄을 이어 쓰기에 좋습니다.

`string` 이 `[]char` 와 동일하기 때문에, string 자료형과 문자로 채워진 array 자료형은 서로 비교할 수 있습니다 : 

<!--versetest-->
<!-- 41 -->
```verse
"abc" = array{'a', 'b', 'c'}    # 성공
"" = array{}                     # 성공 - 비어있는 string 은 비어있는 array 와 동등합니다
```

문자열 사이에 배치된 블록형 주석은 parsing[^Parsing] 중에 제거됩니다 :

<!--versetest-->
<!-- 42 -->
```verse
Text := "abc<#this comment is removed#>def"    # "abcdef" 와 같습니다
```

### ToString()

`ToString()` 함수는 값을 그 값의 문자열 표현으로 변형합니다. 값이 `int`, `float`, `char` 인 경우를 위해 각각의 버전으로 overload 되어 있고, 입력된 값을 그대로 반환하는 `string` 버전도 있습니다.

문자열 보간은 그 내부에 포함된 값에 대해서 암묵적으로 `ToString()` 을 call 합니다.

<!--versetest-->
<!-- 43 -->
```verse
Age := 25
Score := 98.5

# 아래의 내용은 서로 동등합니다 :
Message1 := "Age: " + ToString(Age) + ", Score: " + ToString(Score)
Message2 := "Age: {Age}, Score: {Score}"
# 둘 다 다음과 같이 출력됩니다 : "Age: 25, Score: 98.5"
```

이 특징 때문에, `ToString()` 은 사용자가 이를 직접 call 하지 않는 경우에도 출력에 필수적입니다.

`ToString()` 은 primitive 자료형들에 대해서만 작동합니다. 사용자 정의 class 들과 struct[^Struct] 들은 자동 문자열 변환 기능이 없습니다.


### ToDiagnostic()

`ToDiagnostic()` 함수는 모든 자료형의 값을 받고, 디버깅과 로깅에 유용한 `diagnostic` 을 반환합니다. `ToString()` 이 자료형별로 overload 되어 있고, overload 되지 않은 값에 대해서는 연산하지 않는 반면, `ToDiagnostic()` 은 모든 값을 읽고, 더 상세한 정보를 반환할 수 있습니다 :

<!--versetest
SomeValue:int=1
-->
<!-- 44 -->
```verse
Diagnosis := ToDiagnostic(SomeValue)
```

`ToDiagnostic()` 은 사용자가 볼 수 있는 문자열을 만드는데 쓰인다기보다, 주로 디버깅을 출력하기 위해 쓰입니다. 이것이 반환하는 정확한 양식은 VM 이 구현된 방식에 따라 다를 수 있으며, 버전이 달라질 때 안정성을 보장하지 않습니다.

## Type 이라는 자료형

`type` 이라는 이름의 자료형은 *메타 자료형*(값이 그들 자신인 자료형) 입니다. 모든 Verse 자료형은 `type` 자료형으로 쓸 수 있습니다. 이는 자료형 자체가 전달될 수 있고 제한될 수 있는 파라미터로 쓰이는 parametric functions[^ParametricFunctions] 전반에 걸쳐서 고도로 일반화된 프로그래밍을 가능하게 합니다.

type 을 값으로 가지고 있는 변수나 파라미터를 만들 수 있습니다 : 

<!--versetest-->
<!-- 45 -->
```verse
# type 값을 가질 수 있는 이름
IntType:type = int

# 함수는 type 을 parameter 로 전달 받고, 그것을 자신의 signature 안에서 쓸 수 있습니다
CreateDefault(t:type):?t = false

X:?int = CreateDefault(int)
Y:?string = CreateDefault(string)
not X? and not Y?
```

`:type =` 대신 `:=` 을 쓰면, 어떤 자료형도 이와 같은 방식으로 이름을 지정할  수 있습니다. 이렇게 하면 자료형이 필요한 위치에서 이 이름을 쓸 수 있게 됩니다 :

<!--versetest-->
<!-- 46 -->
```verse
# 사용자가 정의한 자료형들
my_class := class {}
my_struct := struct {Value:int}

# Collections
ArrayType := []int
MapType := [string]int
TupleType := tuple(int, string)
OptionType := ?int

# Functions
FuncType := int->string

# Metatypes
SubtypeValue := subtype(my_class)
TypeLiteralValue := type{_(:int):string}

# 위와 같이 지정하고 나면, 각각의 이름들은 부여받은 자료형으로 쓰이게 됩니다
Pair:TupleType = (7, "seven")
Pair(0) = 7
Which:SubtypeValue = my_class
```

이러한 보편성에 의해, `type` 자료형은 Verse 가 갖는 특징인 '일반화된 프로그래밍(모든 자료형이 추상화 될 수 있는 프로그래밍 방식)'의 근간이 됩니다.


### Type 파라미터

`type` 이라는 자료형의 가장 일반적인 용도는 **where clauses** 에서 매개변수화 된 (일반)함수를 생성하는 것 입니다.

<!--versetest-->
<!-- 47 -->
```verse
# Identity function (항등 함수. 입력받은 값을 그대로 반환하는 함수를 말합니다.) - 어떤 자료형과도 잘 작동합니다
Identity(X:t where t:type):t = X

# *역자 주*
# Identity(        | Identity 라는 이름의 함수는
# X:t              | 자료형이 t 인 파라미터 1(X) 을 입력 받는다
# where t:type)    | 그 자료형 t 는 type 이라는 자료형으로 한다
# :t               | 반환 값의 자료형은 t 로 한다
# = X              | 반환 값 X

# 사용법 예시 - 아래처럼 type 파라미터를 추론할 수 있습니다
Identity(42)        # t = int
Identity("hello")   # t = string
Identity(true)      # t = logic
```

`where t:tpye` 제한은 "`t` 가 어떤 Verse 자료형이든 될 수 있다." 는 것을 의미합니다. 자료형 시스템은 argument(인자) 로부터 `t` 를 추론하고, 함수 전체에 걸쳐서 자료형의 안전성을 보장합니다.

어떤 자료형이든 수용할 수 있는 `where t:tpye` 제한과 별개로, 유효한 자료형을 한정 짓고 싶은 상황이라면 `subtype` 라는 더 구체적인 제한을 쓸 수도 있습니다.

<!-- 48 -->
```verse
# comparable 자료형의 subtype 만 받아들입니다
Sort(Items:[]t where t:subtype(comparable)):[]t =
    Items  # t 가 comparable 자료형이기 때문에, 실제 실행에서는 배열의 element 들을 서로 비교할 수 있습니다 (그럼으로써 Sort 기능이 작동합니다)

# *역자 주*
# Sort(                        | Sort 라는 이름의 함수는
# Items:[]t                    | 자료형이 t 인 데이터의 배열인 파라미터 1(Items) 을 입력 받는다
# where t:subtype(comparable)) | 그 자료형 t 는 comparable 자료형의 subtype 으로 한다
# :[]t                         | 반환 값의 자료형은 자료형이 t 인 데이터의 배열로 한다
# = Items                      | 반환 값 Items
```

매개변수형 함수에 대한 보다 포괄적인 문서를 보시려면 Functions 챕터를 확인하세요.


### First-Class 값으로서의 자료형

자료형이 컴파일 시에만 존재하는 다른 많은 언어들과 달리, Verse 는 자료형을 계산되고, 저장되고, 변경될 수 있는 *first-class values* 로 취급합니다.

<!--versetest-->
<!-- 49 -->
```verse
# 자료형 값을 반환하는 함수
GetTypeForSize(Size:int):type =
    if (Size <= 8):
        int
    else:
        string

# Data structure 안에 자료형을 저장
TypeRegistry:[string]type = map{
    "Integer" => int,
    "Text" => string,
    "Flag" => logic
}

# *역자 주*
# Data Structure : 자료 구조. 데이터를 특정한 방식으로 조직하고 저장하는 구조를 말합니다. 위의 예에서는 map{...} 을 이용하고 있습니다.
# Data Structure 의 유형에는 Map 이외에도 Array, Set, Stack, Que, Linked List, Tree, Graph 등이 있습니다. 각각 자료를 저장하는 방식이 다릅니다.
```

자료형은 서로 다른 함수 사이에서 전달될 수 있습니다 :

<!-- 50 -->
```verse
# Type Parameter(자료형이 type 인 파라미터)를 받는 Helper function
CreateArray(ElementType:type, Size:int):[]ElementType =
    array{}

# Helper function 의 계산 값을 사용하는 function
MakeIntArray():[]int =
    CreateArray(int, 10)

# *역자 주*
# Helper functions : 보조 함수. 유효성 확인을 위한 IsValidName 함수 등, 다른 코드가 특정 작업을 수행하는 데 도움을 주도록 별도로 만들어 둔 함수를 말합니다.
# 위 예시에서는, Helper Function 인 CreateArray 함수의 계산 값을 MakeIntArray 함수가 쓰고 있습니다.
```

### Type 파라미터의 Options 자료형으로의 반환

`t` 가 Type Parameter[^TypeParameter]인 함수에서 `?t` 로 반환하게 함으로써, 그 함수가 어떤 자료형과도 잘 작동하도록 하는게 일반적인 패턴입니다. 하지만 이는 실패할 가능성이 있습니다 :

<!--versetest
MaybeValue(Value:t, Condition:logic where t:type):?t =
    if (Condition?) then option{Value} else false

assert:
    X:?int = MaybeValue(5, false)
    Y:?float = MaybeValue(3.14, true)
<#
-->
<!-- 51 -->
```verse
# 반환 자료형 `t` 는 `Value` 파라미터의 자료형과 반드시 같은 자료형이어야 합니다
MaybeValue(Value:t, Condition:logic where t:type):?t =
    if (Condition?) then option{Value} else false

# *역자 주*
# MaybeValue(        | MaybeValue 라는 이름의 함수는
# Value:t,           | 자료형이 t 인 파라미터 1(Value) 을 입력 받고,
# Condition:logic    | 자료형이 logic 인 파라미터 2(Condition) 도 입력 받는다
# where t:type)      | 그 자료형 t 는 type 이라는 자료형으로 한다 - 시각적으로 파라미터 2 를 수식하는 것으로 보이지만, where 절 특성상 위치가 여기일 뿐, 파라미터 1 의 자료형 t 를 수식합니다.
# :?t                | 반환 값의 자료형은 자료형이 t 인 값이 있으면 그것을 담은 option 자료형으로 하고, 그 값이 없으면 비어있는 option 자료형으로 한다
# =                  | 입력된 파라미터 값으로 다음의 연산을 한다
# if (Condition?)    | 파라미터 2(Condition) 값이 참이면
# then option{Value} | 파라미터 1(Value) 값을 option 자료형으로 반환하고
# else false         | 그렇지 않으면 false 를 반환한다            

# 사용법
X:?int = MaybeValue(5, false)  # option 자료형인 ?int 로 false 를 반환합니다
Y:?float = MaybeValue(3.14, true)  # option 자료형인 ?float 로 option(3.14) 를 반환합니다
```
<!-- #> -->


<!--versetest
MaybeValueExplicit(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
    if (Condition?):
        option{Value}
    else:
        false

assert:
    X:?int = MaybeValueExplicit(int, 5, false)
    Y:?float = MaybeValueExplicit(float, 3.14, true)
assert_semantic_error(3509):
    Maybe818(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
        if (Condition?) then option{Value} else false
    G818():void =
        Z:?int = Maybe818(int, 3.14, true)
<#
-->
<!-- 52 -->
```verse
# 대안 : 명시적으로 type parameter를 전달합니다
MaybeValueExplicit(T:type, Value:t, Condition:logic where t:subtype(T)):?T =
    if (Condition?):
        option{Value}
    else:
        false

# 사용법
X:?int = MaybeValueExplicit(int, 5, false)  # option 자료형인 ?int 로 false 를 반환합니다
Y:?float = MaybeValueExplicit(float, 3.14, true)  # option 자료형인 ?float 로 option{3.14} 를 반환합니다
# Z:?int = MaybeValueExplicit(int, 3.14, true) # 에러 : float 는 int 의 subtype 이 아닙니다
```
<!-- #> -->

이 패턴은 값을 생성할 수도 있고, 생성하지 못할 수도 있는 generic contatiners[^GenericContainers] 와 factory functions[^FactoryFunctions] 에서 특히 유용합니다.


### 자료형 제한

where 절에서의 `type` 제약 규칙은 가장 허용 범위가 넓어서, 모든 Verse 자료형을 수용합니다. 보다 더 구체적일 필요가 있는 경우, Verse 는 추가적인 제약 규칙을 제공합니다 :

<!--versetest-->
<!-- 53 -->
```verse
# 가장 허용 범위가 넓은 경우 : 어떤 자료형이든 사용 가능
Generic(X:t where t:type):t = X

# 더 구체적인 요구 사항이 있는 경우 : comparable 자료형의 subtype 이어야 함
RequiresComparison(X:t where t:subtype(comparable))<decides>:void =
    X = X  # t 가 comparable 자료형이기 때문에 = 를 쓸 수 있습니다

# 그보다 더 구체적인 요구 사항이 있는 경우 : 정확한 subtype 이어야 함
RequiresExactType(X:t, Y:u where t:type, u:subtype(t)):t =
    X  # Y 의 't 와의 호환성'이 보장됩니다
```

자료형 시스템은 컴파일 타임에서 이와 같은 제한을 강제함으로써 유효하지 않은 자료형 사용을 막습니다.


### 한계

`type` 이 강력한 추상화를 가능하게 하지만, 몇 가지 한계도 있습니다.

임의의 자료형에 대한 값을 생성할 방법이 없습니다 :

<!--NoCompile-->
<!-- 54 -->
```verse
# 아래와 같이 할 수 없습니다 - 임의의 자료형 t 를 생성할 방법이 없음
MakeValue(T:type):T = ???  # T=int 일까요? 아니면 T=string 일까요? 반환 자료형이 확정되어 있지 않아 값을 생성할 수 없습니다
```

런타임 중에 자료형을 introspection[^Introspection] 하는 기능이 없습니다 :

<!--NoCompile-->
<!-- 55 -->
```verse
# 아래와 같이 할 수 없습니다 - 런타임 중에 자료형을 introspection 하는 기능이 없습니다.
GetFieldNames(T:type):string = ???
```

`where` 절로 파라미터 목록을 시작할 수 없고, type 파라미터는 자신을 언급하는 파라미터와 함께 기재되어야 합니다 :

<!--versetest
Identity(X:t where t:type):t = X

assert:
    Identity(42)

assert_syntax_error(3100){"MakeDefault85(where t:type):t = false"}
<#
-->
<!-- 56 -->
```verse
# Type 파라미터의 구체적인 자료형은 함수 호출에 제공된 정보로부터 추론될 수 있어야 합니다
Identity(X:t where t:type):t = X

# 정상 : t 가 어떤 자료형인지 argument 로부터 추론됩니다
Identity(42)

# 오류 : 표현식 또는 ')'가 와야 하는 위치에 'where'가 있습니다
# MakeDefault(where t:type):t = false
```
<!-- #> -->

## Any

`any` 자료형은 *모든 자료형의 상위 자료형* 입니다. Verse 의 모든 자료형은 `any` 자료형의 하위 자료형 입니다. 그래서 `any` 자체는 아주 제한적인 연산만을 지원합니다. 즉, `any` 자료형으로 지원하는 모든 기능은 그게 무엇이든 다른 모든 자료형들에 의해서도 구현되어 있어야 합니다. 실질적으로, `any` 자료형으로 직접 할 수 있는 일들은 거의 없습니다. 그럼에도 불구하고 이 자료형에 대해 이해하는 것은 중요합니다. 서로 다른 종류의 자료형이 섞여있는 코드를 다루는 경우, 자료형 검사기가 더 명확한 자료형을 할당할 수 없는 경우에 이것을 쓸 필요성이 생기기 때문입니다.

`any` 자료형이 등장하는 경우들 중 하나는, 서로 호환되는 상위 자료형이 없는 여러 값들을 결합해야 하는 경우입니다. 예를 들어 :

<!--versetest
letters := enum:
    A
    B
    C

letter := class:
    Value : char
-->
<!-- 57 -->
```verse
Main(Arg : int) : void =
    X := if (Arg > 0) then:
        letters.A
    else:
        letter{Value := 'D'}
```
이 예시에서, 코드는 `X` 에 `letters` 자료형 값 또는 `letter` 자료형 값을 할당합니다. 이 두 자료형은 서로 연관되어 있지 않기 때문에, 컴파일러는 `X` 에 그들 사이의 최하위 공통 자료형인 `any` 자료형을 할당합니다.

`any` 자료형의 더욱 유용한 용도는 문법적으로는 필요하지만 실제로는 쓰이지 않는 파라미터의 자료형으로 쓰이는 것입니다. 이 패턴은 특정한 method[^Method] 의 signature 를 필요로 하는 interface 를 실행하는 경우에 발생할 수 있습니다.

<!--versetest-->
<!-- 58 -->
```verse
FirstInt(X:int, :any) : int = X
```
위 예에서, 두번째 파라미터는 무시됩니다. 이는 어떤 자료형도 될 수 있고, 어떤 값도 될 수 있기 때문에, `any` 자료형이 주어집니다.

```verse
# *역자 주*
# 위 코드를 매개변수형 자료형(parametric type) 으로 표현하면 다음과 같습니다. 이렇게 써도 두번째 파라미터는 무시됩니다.
FirstInt(X:int, Y:t where t:type) : int = X
```

더 일반적인 코드에서는, 위와 같이 *매개변수형 자료형(parametric type)* 을 사용하는 형태로도 같은 개념을 표현할 수 있습니다. 이렇게 하면 함수를 유연하면서도 정확하게 유지할 수 있습니다. 

<!--versetest-->
<!-- 59 -->
```verse
First(X:t, :any where t:type) : t = X
```

위 버전은 자료형이 `t` 인 값을 받아 작동하고, 자료형이 `t` 인 값을 반환합니다. 자료형이 `any` 인 사용되지 않은 argument 는 무시됩니다. 


## Void

`void` 자료형은 유의미한 결과가 없음을 의미하며, 결과값이 반환되지 않는 경우에 쓰입니다. 기술적으로, `void` 는 어떤 값이든 받아서 `false` 로 평가하는 함수입니다.

이런 디자인은 반환 자료형이 `void` 인 함수가 어떤 자료형으로든 평가될 수 있는 body 부분을 가질 수 있게 해주며, 동시에 그 함수를 호출한 쪽에서 그 결과를 쓸 수 없도록 보장합니다. 이와 같은 함수의 body 부분은 그것이 생성한 값을 `void` 로 보내고, 그 `void` 는 받은 값을 폐기한 뒤 `false` 를 반환합니다.

값을 계산하는게 아니라 effect 를 시현하는게 목적인 함수는 `void` 반환 자료형을 갖습니다.

<!--versetest-->
<!-- 60 -->
```verse
LogMessage(Msg:string) : void =
    Print(Msg)
```

위에서, `LogMEssage` 는 (printing) 이라는 행동을 수행하지만, 그 값을 반환하지는 않습니다. 반환 자료형 `void` 가 그것을 명시적으로 보여줍니다.


### void, true, tuple() 그리고 false

Verse 에는 "여긴 아무것도 없어요" 를 표현하는 값이 하나 밖에 없습니다. 그것은 `false` 또는 `()` 라고 쓸 수 있고, `void`, `true`, 그리고 `tuple()`[^Tuple] 모두 이 값을 의미합니다. 이들은 서로 호환됩니다 :

<!--versetest
assert:
    Nothing:void    = false
    Unit:tuple()    = false
    Flag:true       = false
    Unit = ()
    Unit = false
    Nothing = false
    Flag = false
<#
-->
<!-- 61 -->
```verse
Nothing:void    = false
Unit:tuple()    = false
Flag:true       = false

# *역자 주*
# 여기서 말하는 tuple() 은 '내부가 비어있는' tuple 만을 말하는 것이고, tuple 자료형 자체를 말하는 것은 아닙니다.
# 값을 나타내는 문맥에서 단독으로(앞에 함수 이름 없이) 쓰인 () 는 비어있는 tuple 을 의미합니다.

# 모두 같은 값입니다
Unit = ()
Unit = false
```
<!-- #> -->

`true` 는 `logic` 의 하위 자료형입니다. 그래서 위의 unit value[^UnitValue] 는 logic 자료형이 요구되는 위치에도 전달될 수 있습니다 :

<!--versetest
assert:
    Flag:true = false
    AsLogic:logic = Flag
<#
-->
<!-- 62 -->
```verse
Flag:true = false
AsLogic:logic = Flag

# *역자 주*
# 위에서 true 는 논리를 나타내는 자료형을 의미하나, false 는 그렇지 않습니다.
# 위에서 false 는 unit value(의미 있는 데이터가 없음을 나타내는 값)를 의미합니다.
```
<!-- #> -->

empty value(unit value)가 빈 container(내부 원소가 없는 array 또는 map) 자리를 대신 차지하기도 합니다. 비어있는 array 나 map 자료형이 필요한 곳이라면 어디든 `false` 를 쓸 수 있습니다.

<!--versetest
assert:
    Empty:[]int = false
    Empty.Length = 0
    Empty = false
<#
-->
<!-- 63 -->
```verse
Empty:[]int = false
Empty.Length = 0        # Length 값이 0 이라는 것 - false 가 비어있는 array 와 같다는 것을 나타냅니다
Empty = false
```
<!-- #> -->

`void` 와 `true` 는 optionals, arrays, 그리고 maps 자료형을 통해 호환됩니다. 

<!--versetest
assert:
    MaybeVoid:?void = option{0}
    MaybeTrue:?true = MaybeVoid
    MaybeTrue?
<#
-->
<!-- 64 -->
```verse
MaybeVoid:?void = option{0}
MaybeTrue:?true = MaybeVoid     # ?void 와 ?true 가 서로 호환됩니다
```
<!-- #> -->

#### 자료형 이름 말고, 값을 쓰세요

`void` 는 자료형 이름을 나타내고, 그 unit value 는 `false` (또는 `()`) 입니다. 문자 그대로 `:void` 라고 선언된 파라미터에는 어떤 값이든 넣을 수 있으므로, 그 자리에 자료형 이름을 넣는다고 하더라도 때때로 정상 작동하기도 합니다. 하지만 `void` 가 type parameter 를 통해 그 함수의 파라미터로 전달되면, 이런 방식은 작동하지 않습니다. 그러니, 자료형 이름 말고 값을 쓰셔야 합니다 :

<!--versetest
assert_valid:
    IgA(:void):int = 42
    G909a():void =
        X := IgA(void)
assert_semantic_error(3509):
    holder909(t:type) := interface:
        Method(X:t):t = X
    holder909_void := holder909(void)
    c909 := class(holder909_void) {}
    G909b():void =
        C := c909{}
        C.Method(void)
assert_valid:
    holder909b(t:type) := interface:
        Method(X:t):t = X
    holder909b_void := holder909b(void)
    c909b := class(holder909b_void) {}
    G909c():void =
        C := c909b{}
        C.Method(false)
Ignore(:void):int = 42
assert:
    Ignore(false) = 42
<#
-->
<!-- 65 -->
```verse
Ignore(:void):int = 42

Ignore(false)    # 정상 - false 가 unit value 를 의미하므로
Ignore()         # 정상

# `:void` 파라미터는 어떤 값이든 받을 수 있으므로, '값' 이 아니라 '자료형 이름' 이라고 하더라도 여기 들어갈 수는 있습니다
Ignore(void)     # 정상. 하지만 문맥이 오해되고 있으므로, '값' 에 해당하는 `false` 를 넣는게 더 좋습니다.

# type parameter(자료형이 type 인 파라미터) 자리에 void 가 bind 되는 경우, '자료형 이름' 은 거절되므로, '값' 을 bind 해야 합니다 :
holder(t:type) := interface:
    Method(X:t):t = X

# C.Method(void)    # 오류 - 자료형 이름인 'void' 를 bind 했으므로
# C.Method(false)   # 정상 - 값인 false 를 bind 했으므로
```
<!-- #> -->

!!! 주의
    마지막 에러는 *"`true` 자료형에 해당하는 값이 필요한 곳에 `true` 자료형과 호환되지 않는 인수가 전달되었습니다."* 라는 오류 메세지를 송출합니다. 양쪽 모두 `true` 로 표현되지만, 자료형 표현식의 자료형이 같은 방식으로 표시되기 때문입니다. 만약 어떤 자료형이 자기 자신과 호환되지 않는다는 내용의 메시지를 보신다면, 값이 필요한 곳에 자료형 이름이 전달되고 있는 것은 아닌지 확인 하십시오.


#### 변환은 단방향 입니다

모든 값은 `void` 로 변환될 수 있고, 이는 일반적인 파라미터 위치에 놓인 컨테이너들에도 적용됩니다. 즉, `[]void` 가 필요한 위치에 `[]int` 를 쓸 수도 있습니다. 하지만 `[]void` 에 bind 된 *type parameter* 는 불변이므로, 이 자리에는 오직 `[]void` (또는 `[]true`) 만 올 수 있습니다 :

<!--versetest
assert_valid:
    Main():void =
        X:void = 1
assert_valid:
    Sink(:[]void):void = {}
    Main():void =
        Y:[]int = array{1}
        Sink(Y)
assert_semantic_error(3509):
    box(t:type) := class:
        Put(:t):void = {}
    Main():void =
        Y:[]int = array{1}
        box([]void){}.Put(Y)
<#
-->
<!-- 66 -->
```verse
X:void = 1              # 정상 - 모든 값은 void 로 변환될 수 있습니다

Sink(:[]void):void = {}
Y:[]int = array{1}
Sink(Y)                 # 정상 - []int 는 []void 가 필요한 위치에 쓰일 수 있습니다

box(t:type) := class:
    Put(:t):void = {}

# box([]void){}.Put(Y)  # 오류 - []void 에 bind 되어있는 type parameter 는
                        # 불변이므로, []int 가 맞지 않습니다 (*역자 주* - Y 의 자료형이 []int 이므로, []int 를 쓰고 있는 상태입니다)
```
<!-- #> -->

[^Intrinsics]: 내장함수. 별도의 소스 없이, 컴파일러가 직접 정의하고 지원하는 functions 를 말합니다.
[^RuntimeInternals]: 런타임 내부 구현 요소. 프로그램이 실행되는 동안 실제로 연산을 수행하고 데이터를 관리하는 시스템 내부의 세부 구현 사항을 말합니다.
[^FirstClassValue]: 일급 객체 값. (1) 함수의 실질적인 매개변수가 될 수 있고 (2) 함수의 반환 값이 될 수 있고 (3) 할당의 대상이 될 수 있고 (4) 비교연산을 적용할 수 있는 객체를 일급 객체라고 합니다.
[^NestedFunction]: 중첩 함수. 어떤 다른 함수의 내부에 선언된 함수를 말합니다.
[^Integers]: 정수를 표현할 수 있는 자료형을 말합니다. 1, 10, 100 등을 표현할 수 있습니다.
[^StringInterpolation]: 문자열 보간. 문자열(String) 안에 값이나 표현식을 삽입하는 방식을 말합니다. 예를 들어, Message := "Current level: {Level}" 라는 코드는 쌍따옴표로 표시되는 문자열 내부에 {Level} 이라는 값을 삽입하고 있습니다.
[^Persisted]: 프로그램의 실행이 끝나거나 환경이 바뀌어도 계속 유지되도록 저장된 데이터를 말합니다.
[^Literals]: 리터럴. Damage := 100 에서의 100 처럼, identifier 를 사용하지 않고 직접 입력된 값을 말합니다. 만약 identifier 를 사용한다면 Damage := BaseDamage 처럼 표현될 수 있을 것입니다.
[^Overflow]: 오버플로. 컴퓨터의 정수 연산 계산 결과가 허용 범위를 초과할 때 발생하는 오류를 말합니다.
[^VM]: 버추얼 머신 (Virtual Machine). 프로그래밍 언어로 작성된 코드를 실행하기 위해 소프트웨어로 구현한 가상의 런타임 환경을 말합니다.
[^VerseVM]: Verse Virtual Machine. Verse를 실행하기 위해 마련된 별도의 가상 머신을 말합니다.
[^BPVM]: Blueprint Virtual Machine. Blueprint 의 실행 바이트코드를 처리하는 가상 머신을 말합니다.
[^UnaryNegation]: 단항 부정. 하나의 피연산자 앞에 마이너스(-) 기호 또는 부정 연산자(!, ~)를 붙여 값을 반전시키는 연산을 말합니다. 64-bit 의 int 범위 최소값은 -9,223,372,036,854,775,808 이고, 최대값은 9,223,372,036,854,775,807 입니다. 따라서, 최소값을 단항 부정하면 -(-9,223,372,036,854,775,808) = 9,223,372,036,854,775,808 이 되므로, 범위의 최대값보다 1 커지게 됩니다. 즉, 본문의 의미는 이 1 차이에 의한 overflow 에 의해서도 (MathIntrinsicCallFailure) 가 발생한다는 것입니다.
[^Rationals]: 유리수. 즉, 분수로 나타낼 수 있는 수를 말합니다.
[^LowestTerms]: 기약분수. 분모와 분자의 공약수가 1뿐이어서 더 이상 약분할 수 없는 분수를 말합니다.
[^NarrowingConversion]: 축소 변환. 더 큰 범위나 높은 정밀도를 가진 데이터 자료형을 더 작은 범위나 낮은 정밀도를 가진 데이터 자료형으로 변환하는 것을 말합니다. 축소 변환되는 경우, 정밀한 값을 갖는 데이터 부분이 손실되거나, overflow 가 발생할 수 있습니다. 1.25L 짜리 음료수를 255ml 짜리 컵에 전부 쏟아 부으면, 음료(Data)가 넘쳐서(overlow) 손실되기 마련인 점을 생각해보면 되겠습니다.
[^Overload]: 오버로드. 같은 클래스에 이름은 같고 매개변수만 다른 메서드를 여러개 만드는 것을 말합니다. 예를 들어, Calculate 라는 클래스 안에 서로 다른 매개변수를 쓰는 add(int a, int b) 와 add(float a, float b) 를 동시에 정의할 수 있는데, 이를 두고 add 라는 함수가 overload 되어있다고 표현할 수 있습니다.
[^Signature]: 시그니처. 함수 시그니처 라고도 합니다. 함수(Function)를 호출하는 방법과 규격에 대한 명세를 말합니다. 그 구성요소로는 함수의 이름, 매개변수 목록, 반환 자료형 등이 있습니다. 선언부에 기재된 이와 같은 정보로 인해, 개발자들은 함수 내부 코드를 다 읽어보지 않아도 해당 함수를 쓰기 위해 어떤 데이터를 넣어야 할지 파악할 수 있습니다.
[^Domain]: 정의역. 함수에 입력할 수 있도록 허용된 수나 값들의 전체 범위를 말합니다. Domain 의 경계값 이라는 것은, 그 범위의 끝에 있는 값들을 말합니다. 예를 들어, 정의역이 '0 보다 큰 integer' 로 정의되어 있다면, 0 은 Domain 에 포함되지 않는 경계값이고, 1 은 Domain 에 포함되는 경계값 입니다.
[^BreakTiesToEven]: 반올림 방식의 하나를 말합니다. Banker's rounding 이라고도 합니다. 반올림할 자리가 정확히 중간값(0.5 등) 인 경우, 가장 가까운 짝수로 계산하되, 앞자리가 홀수이면 큰 방향의 짝수로, 앞자리가 짝수이면 작은 값의 짝수로 계산합니다. 예를 들어 2.5 는 2 로 계산되고, 3.5 도 4 로 계산됩니다.
[^NamedConstants]: 명명된 상수. 고유한 식별자(이름)를 부여받아 코드에서 해당 이름으로 참조할 수 있는 상수를 말합니다.
[^Guard]: 가드. 조건문에서, 조건의 성립 여부를 확인하는 표현식을 말합니다. 예를 들어, if (Health > 0): Print("Alive") 라는 조건문이 있다면, Health > 0 부분이 guard 입니다.
[^CodePoint]: Unicode 에서, 각각의 문자에 부여한 고유한 숫자 값을 말합니다. 예를 들어, 글자 'A' 의 code point 는 U+0041 이고, '가' 의 code point 는 U+AC00 입니다. 이러한 code point 를 실제 메모리에 저장하려면 바이트(Byte) 단위로 인코딩해야 하는데, UTF-8 이 이를 위한 대표적인 인코딩 방식입니다. UTF-8 은 Code Point의 크기에 따라 1~4바이트를 사용해서 저장합니다. 예를 들어, U+0041 를 저장하려면 1 바이트가 필요하고, U+AC00 을 저장하려면 3 바이트가 필요합니다. 그리고 이때 UTF-8 이 저장을 위해 사용하는 기본 단위인 '1 바이트' 가 곧 UTF-8 의 Code Unit 입니다. (참고로, 모든 인코딩 방식에서의 Code Unit 이 1 바이트인 것은 아닙니다. 예를 들어, UTF-16 인코딩 방식에서의 Code Unit 은 2 바이트 입니다.)
[^StringInterpolation]: 문자열 보간. 문자열 안에 변수나 표현식의 값을 삽입하여 문자열을 완성하는 것을 말합니다.
[^EscapeSequences]: 이스케이프 시퀀스. 문자열이나 문자 리터럴 안에서 일반적인 문자 입력 방식으로 표현하기 어려운 문자를 특별한 기호 조합으로 나타내는 표기법을 말합니다. 예를 들어, \n 은 줄바꿈을, \t 는 탭 입력을 의미합니다. 다른 언어에서는 보통 역슬래시(\) 를 접두사로 사용해 표현하지만, Verse 의 숫자 escape sequences 의 경우 아래의 예와 같이 '0o' (8진수 숫자 접두사) 또는 '0u' (유니코드 code point 접두사) 를 쓰고 있습니다.
[^Parsing]: 구문 분석. 프로그래밍 언어의 소스 코드를 분석하여 문법적 구조를 파악하는 과정을 말합니다. 컴파일(소스 코드를 다른 형태의 코드나 실행 가능한 형태로 변환하는 과정)을 구성하는 내부의 여러 단계들 중 하나입니다. 일반적인 컴파일 과정에서, 소스 코드는 (1) 어휘 분석(Lexical Analysis) (2) 구문 분석 (Parsing) (3) 의미 분석 (Semantic Analysis) 절차를 거쳐 기계어(또는 바이트코드)로 변환됩니다.
[^Struct]: 구조체. 서로 다른 여러 자료형의 데이터를 하나로 묶은 사용자 지정 자료형 입니다. 한 대상과 관련된 여러 특성을 한번에 관리하기 위해 씁니다. 예를 들어, 자료형이 float 인 AmountOfDamage, 자료형이 Emumeration 인 DamageType, 자료형이 Boolean 인 CanBeBlocked 라는 구성 요소들을 모아 '피해'와 관련된 여러 특성을 관리하는 DamageInfo 라는 이름의 struct 로 만들 수 있습니다.
[^VM]: 가상 머신(Virtual Machine). 프로그램의 코드를 실행하는 가상의 실행 환경을 말합니다.
[^ParametricFunctions]: 매개변수형 함수. Generic Functions(일반 함수)와 대비되는 개념입니다. Generic Functions 는 매개변수의 자료형이 미리 정해져 있는데 반해, Parametric Functions 는 자료형 자체를 매개변수로 취급할 수 있습니다.
[^TypeParameter]: 함수가 갖는 파라미터들 중, 자료형이 Type 인 파라미터를 말합니다.
[^GenericContainers]: 제네릭 컨테이너. 특정 자료형에 한정되지 않고 다양한 자료형의 데이터를 담을 수 있는 컨테이너를 말합니다.
[^FactoryFunctions]: 팩토리 함수. 객체나 데이터 등의 생성을 담당하는 함수를 말합니다. 요청한 조건에 따라 생성에 성공하거나 실패할 수 있습니다. 어떤 함수가 다른 함수에 쓸 배열을 생성한다면, 그 함수는 Factory function이면서 동시에 Helper function 일 수 있습니다.
[^Introspection]:  인트로스펙션. 실행 중인 객체의 클래스나 메서드, 속성 같은 내부 정보를 스스로 조사하는 기능을 말합니다.
[^Method]: 멤버 함수. 다른 객체나 클래스에 소속된 함수를 의미합니다. 이와 대조적으로, 독립적으로 존재하는 함수는 Function 이라고 부르며 구분합니다.
[^Tuple]: 튜플. 서로 관련된 여러 값을 하나의 값으로 묶어 놓은 자료형을 말합니다. 내부에 서로 다른 자료형을 섞어서 담을 수 있고, 생성할 때 개수가 고정되므로 한 번 만들면 내부 값을 수정할 수 없다는 특징이 있습니다. 예를 들어, PlayerInfo : tuple(int, string, logic) = (1, "Hero", true) 와 같은 코드에서, PlayerInfo 의 자료형이 tuple 입니다. (이와 달리 Array 는 내부에 모두 같은 자료형만 담을 수 있고, 생성된 이후에도 요소를 추가하거나 삭제할 수 있으며, 내부의 특정 위치 값도 수정할 수 있습니다.)
[^UnitValue]: 유닛 벨류. void 등으로 표현되는, '의미 있는 데이터가 없음을 나타내는 값' 을 말합니다.
