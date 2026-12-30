# Container 유형들

Verse 에는 다섯 가지 container 유형이 있습니다. optional (`?t`) 은 값을 보관할 수도 있고 아무 값도 보관하지 않을 수도 있습니다. tuple 은 자료형이 서로 다를 수 있는 고정된 갯수의 값을 그룹화 합니다. array (`[]t`) 는 한 종류의 자료형 값을 몇 개든 가질 수 있고, index 를 이용해서 그 값에 접근할 수 있습니다. map (`[k]v`) 은 key 와 값을 연결합니다. `weak_map` 은 key 를 보존하지 않는 방식의 map 이고, 이는 영구 저장 방식의 근간이 됩니다.


## Optionals

optional 은 변경할 수 없는(immutable) container 입니다. 이는 `t` 자료형 값을 보관하거나, 아니면 아무것도 보관하지 않습니다. 이 자료형은 `?t` 로 표기합니다. Optional 은 값이 존재할 수도 있고 존재하지 않을 수도 있는 경우에 유용합니다. (1) map 에서 key 를 조회하는 경우 또는 (2) 실패할 수 있는 함수를 call 하는 경우가 그와 같은 경우에 해당합니다. 자료형 자체에 이와 같은 가능성을 명시적으로 표시함으로써, Verse 는 프로그래머들에게 "결과 없음" 에 해당하는 경우들에 대한 직접적이고 지속적인 제어 권한을 부여합니다. 그럼으로써 ad hoc error codes[^AdHocErorrCodes] 또는 special values[^SpecialValues] 에 대한 의존성을 없앨 수 있습니다.

`option{...}` 를 쓰면 비어있지 않은 optional 을 쓸 수도 있습니다. 이를 이용하면 사용하려는 값의 자료형을 optional 도 포장할 수 있습니다. 다음은 그 예입니다 :

<!--versetest-->
<!-- 01 -->
```verse
A:?int = option{42}    # integer 42 를 보관하는 optional
```

"값 없음" 을 표시하고 싶으신 경우, `false` 라는 특별한 상수를 쓰시면 됩니다. 이것은 Verse 가 비어있는 optional 을 표시하는 방식입니다 :

<!--versetest-->
<!-- 02 -->
```verse
var B:?int = false     # 이 optional 은 element 가 없습니다
B = false              # 여전히 비어있습니다
```

optional 에서 element 를 추출하려면, optional 표현식 뒤에 `?` 를 쓰시면 됩니다. 이것은 `<decides>` 라는 표현식을 생성합니다. 그렇게 생성된 표현식은 optional 이 element 를 가지고 있으면 성공으로 처리되고, element 를 가지고 있지 않으면 fail 로 처리됩니다. 예를 들면 다음과 같습니다 :

<!--versetest-->
<!-- 03 -->
```verse
A:?int = option{42}
A? + 2 = 44            # A 가 42 를 보관하고 있기 때문에 성공으로 처리되고, 44 를 반환합니다
```

만약 `A` 가 `false` 였다면, `A?` 를 사용하려는 시도는 fail 로 처리되었을 것이고, 전체 연산도 fail 로 처리되었을 것입니다. 다음의 fail 로 처리되는 예시가 이를 확실히 보여줍니다 :

<!--versetest-->
<!-- 04 -->
```verse
B:?int = false
not B?                 # B 가 false 이고 아무런 element 도 가지고 있지 않으므로 fail 로 처리됩니다
```

이는 Verse 가 어떻게 effect 의 시스템 안에 optional 을 긴밀하게 통합하고 있는지 보여줍니다 : 값의 존재와 부존재 여부에 따라 전체 연산의 성공 또는 실패 처리가 결정되는 것입니다.

`option{...}` 형식은 반대 방향으로도 작동합니다. `<decides>` 효과를 갖는 연산을 `optional{...}` 로 포장하면, 그 자료형이 optional 이 됩니다. 성공으로 처리되면 비어있지 않은 optional 을 얻게 되고, 실패로 처리되면 `false` 를 얻게 됩니다 :

<!--versetest-->
<!-- 05 -->
```verse
GetAFloatOrFail()<transacts><decides>:float = 3.14

MaybeAFloat := option{GetAFloatOrFail[]}
MaybeAFloat? = 3.14
```

다음의 둘은 서로 반대입니다 : `?` 는 optional 을 `<decides>` 표현식으로 바꾸고, `option{...}` 은 `<decides>` 표현식을 optional 로 바꿉니다.

optional 값 자체는 immutable(바꿀 수 없는 값) 입니다. 하지만 변수 안에 optional 을 보관해둔 뒤, 그 변수가 가리키는 optional 을 변경할 수는 있습니다. `set` 이라는 keyword 가 이를 위해 쓰입니다 : 

<!--versetest-->
<!-- 06 -->
```verse
var C:?int = false
set C = option{2}      # C 가 이제 2 를 보관하고 있는 optional 을 참조합니다
C? = 2                 # C 가 비어있지 않기 때문에 성공으로 처리됩니다
```

이 능력은 시간에 걸쳐서 성공과 실패 처리 여부를 추적하는데 유용합니다. 점진적으로 결과를 연산하다가 성공 처리될 때에만 변수를 업데이트 하는 경우가 그와 같은 경우의 예입니다.

흔한 사용례는 지정된 변수에 저장되어 있을 수도 있고, 저장되어 있지 않을 수도 있는 대상을 찾는 경우 입니다. `FindIndex` 라는 함수가 integer 들로 구성된 array 를 조회하고, 당신이 원하는 index 의 element 를 반환한다고 가정 해보세요. 그 element 가 존재한다면 그 함수는 `option{index}` 을 반환합니다. 그리 만약 그 element 가 존재하지 않는다면 `false` 를 반환합니다. 이로써 그 함수를 호출한 측에서 무엇을 할지 안전하게 결정할 수 있게 되는 것입니다 :

<!--versetest-->
<!-- 07 -->
```verse
FindIndex(Values:[]int, Target:int):?int =
    for (I := 0..Values.Length-1):
        if (Values[I] = Target) then return option{I}
    return false

Found := FindIndex(array{10, 20, 30}, 20)
Found? = 1                  # optional 을 unwrap 합니다

Missing := FindIndex(array{10, 20, 30}, 99)
not Missing?                # unwrap 할 대상이 없습니다
```

반환 자료형인 `?int` 는 그 조회가 아무것도 탐지하지 못할 수도 있음을 signature 에 명시하므로, 호출하는 쪽에서 해당 상황에 대한 처리를 누락할 수 없습니다.


## Tuple

Tuple 은 둘 이상의 값을 묶는 container 입니다. array 와 달리, tuple 은 자료형이 서로 다른 여러 값들을 조합하고, 그것들을 하나의 단위로 다룰 수 있습니다. Tuple 의 element 는 나열한 순서대로 배치되고, index 라고 불리는 그 위치 정보를 이용해서 접근할 수 있습니다. Tuple 은 element 의 갯수를 compile time 중 언제든 알 수 있기 때문에, 간단하게 생성하고, 안전하게 쓸 수 있습니다.

*tuple* 이라는 용어는 *quadruple*, *quintuple*, *sextuple* 등에서 만들어진 것입니다. 개념적으로 tuple 은 (1) 순서가 정해진 field[^Field] 들에 채워진 이름이 지정되지 않은 데이터 구조, 또는 (2) 크기가 고정되어 있으며 각 element 의 자료형이 다를 수 있는 array 와 같습니다.

괄호 안에 쉼표로 구분된 표현식 목록을 넣음으로써 tuple literal 을 쓸 수 있습니다. 예를 들면 다음과 같습니다 :
Write a tuple literal by enclosing a comma-separated list of expressions in parentheses. For example:

<!--versetest-->
<!-- 08 -->
```verse
Tuple1 := (1, 2, 3)
```

각 element 들의 순서는 고려되어야 합니다. 그러므로, `(3, 2, 1)` 은 완전히 다른 값입니다. Tuple 에는 여러 자료형을 섞어 쓸 수 있기 때문에, 다음처럼 쓸 수도 있습니다 :

<!--versetest-->
<!-- 09 -->
```verse
Tuple2 := (1, 2.0, "three")

# *역자 주*
# 세 element 의 자료형이 각각 순서대로 int, float, string 입니다. 
```

한 Tuple 을 다른 Tuple 의 element 로 쓸 수도 있습니다 :

<!--versetest-->
<!-- 10 -->
```verse
X:tuple(int,tuple(int,float,string),string) = (1, (10, 20.0, "thirty"), "three")
```

Tuple 은 함수에서 여러 값을 return 받고 싶을 때 유용합니다. 또, struct 또는 class 를 정의할 때 발생하는 overhead[^Overhead] 없이 여러 값들을 경량화된 그룹으로 묶고 싶을 때도 유용합니다. Tuple 자료형은 `tuple` 이라는 keyword 뒤에 각 element 의 자료형들을 씀으로써 입력할 수 있습니다. 하지만 대부분의 경우 컴파일러가 이를 추론하기도 합니다. 예를 들어, `MyTuple : tuple(int, float, string) = (1, 2.0, "three")` 라고 쓸 수도 있지만, 더 간단히 `MyTuple := (1, 2.0, "three")` 라고 쓰고, 자료형은 컴파일러가 추론하도록 할 수 있습니다.

Tuple 의 element 에 접근하려면 괄호와 함께 쓰이면서 0 부터 시작하는 index operator 를 이용합니다. 만약 대상이 되는 Tuple 이 `MyTuple := (1, 2.0, "three")` 라면, `MyTuple(0)` 은 integer `1` 이고, `MyTuple(1)` 은 float `2.0` 이고, `MyTuple(2)` 은 `"three"` 입니다. 컴파일러가 모든 tuple 내부의 element 갯수를 알고 있기 때문에, tuple 의 indexing 은 실패로 처리될 수 없습니다 : 그러므로, 범위를 벗어난 index 에 대한 모든 접근은 compile-time error 로 처리됩니다.

Tuple 의 또 다른 기능은 *확장(expansion)* 입니다. 어떤 함수에 Tuple 을 단독 인자로 넘기면, Verse 는 마치 각 element 가 개별적으로 전달되어 그 함수를 호출한 것처럼 자동으로 그 tuple 의 element 수를 확장합니다. 예를 들면 다음과 같습니다 :

<!--versetest-->
<!-- 11 -->
```verse
Describe(Count:int, Name:string):string = "{Count} {Name}"

MyTuple := (1, "two")
Describe(MyTuple) = "1 two"   # Describe(1, "two") 로 확장됩니다
```

Tuple 은 structured concurrency[^StructuredConcurrency] 확보에도 중요한 역할을 합니다. `sync` 표현식은 여러 result 들로 이뤄진 tuple 을 생성하고, 시간의 흐름에 따라 전개되는 여러 연산들이 동시에 평가될 수 있도록 해줍니다. 이와 같은 방식으로, tuple 은 편리한 그룸화 매커니즘을 제공할 뿐 아니라, 동시성 연산을 구성하기 위한 기반도 제공합니다.

또, Tuple 은 array 연결 operator 인 `+` 와 `+=` 를 이용하면 자동으로 array 로 변환될 수 있습니다. 자세한 내용은 [From Tuples to Arrays](#from-tuples-to-arrays) 를 확인하세요. 


## Arrays

Array 는 동일한 자료형 `t` 값을 0 개 이상 가질 수 있으며, 변경할 수 없는 container 입니다. Array 의 element 들은 순서를 가지며, 0 부터 시작하는 index 를 이용해서 각 element 에 접근할 수 있습니다. `[]int` 나 `[]float` 처럼, 대괄호와 element 들의 자료형을 이용해서 array 들을 표현하고, literal 형식으로는 `array{...}` 처럼 씁니다. 예를 들면, `A : []int = array{}` 는 비어있는 array 를 만들고, `B : []int = array{1, 2, 3}` 는 integer 세 개로 이뤄진 array 를 만듭니다. Index 를 이용해서 element 에 접근하는 것은 실패 처리될 수 있는 연산입니다 : 앞선 Array B 를 예로 들면, `B[0]` 는 값 `1` 을 반환하며 성공 처리 되지만, `B[10]` 은 범위 내에 그 index 가 없기 때문에 실패 처리됩니다.

Array 들 끼리는 `+` operator 로 이어 붙일 수 있습니다. 또, `var` 로 선언된 경우에는 축약형 operator 인 `+=` 로 연장할 수 있습니다. 예를 들어, `var C:[]int= B + array{4}` 와 같이 적으면 `C` 는 `array{1,2,3,4}` 가 됩니다. 이어서 `set C += array{5}` 라고 적으면 `C` 는 `array{1,2,3,4,5}` 가 됩니다. 이들 operator 들은 tuple 에도 바로 쓸 수 있고, 그렇게 한 경우에는 자동으로 array 로 변환됩니다. Array 의 길이는 `.Length` member 로 접근해 쓸 수 있습니다. 그러니까, 이 예에서 `C.Length` 는 `5` 를 반환합니다. Element 들은 언제나 그것들이 기입된 순서대로 저장되며, indexing 은 `0` 부터 시작됩니다. 그러므로 `array{10,20,30}[0]` 는 `10` 이고, 모든 array 의 마지막 유효한 index 는 언제나 그 length 값보다 1 작습니다.

Array 자체는 내용을 변경할 수 없지만, `var` 로 선언된 변수는 새 array 를 다시 할당 받을 수 있어서, 그 element 들이 변경된 것으로 보일 수 있습니다. 예를 들어, `var D:[]int = array{1,2,3}` 는 `set D[0] = 3` 와 같이 업데이트 할 수 있고, 그 결과 `D` 는 `array{3,2,3}` 가 됩니다. 이렇게 했을 때 실제로 진행되는 것은 Verse 가 특정된 element 를 반영하여 내부적으로 아예 새로운 array 를 만들어 내는 것입니다. 그러니까 사실상, `set D[0] = 3` 는 `set D = array{3,D[1],D[2]}` 로 컴파일 됩니다. 기존의 array 는 다른 변수가 그것을 참조하고 있는 경우에는 계속 잔존합니다. 예를 들어, 만약 `A` 와 `B` 가 모두 `array{1}` 인 상태에서 `A[0]` 를 업데이트 한다면, `A` 와 `B` 가 서로 달라지게 됩니다. 이 경우 `A[0]` 는 이제 `2` (*역자 주* - 앞서 A[0] 를 2 로 변경한다는 코드가 달리 없으므로, 반드시 2 여야 하는 것은 아닙니다. 단지 무엇으로 변경하든 그 변경한 값으로 변경되므로, 업데이트 한 `A` 와 업데이트 하지 않은 `B` 의 0 번 index 값이 서로 달라지게 된다는 것이 이 문장의 의미입니다.) 이고, `B[0]` 는 여전히 `1` 입니다. 

Array 는 자료형이 같은 여러 값들을 저장하고자 하는 경우에 유용합니다. `Players:[]player = array{Player1,Player2}` 와 같이 플레이어의 목록을 만드는 경우가 그 예입니다. 배열의 element 에는 index 로 접근할 수 있고, 예를 들어 `Players[0]` 는 첫번째 플레이어를 가리킵니다. Indexing 이 실패로 처리될 수 있기 때문에, array 는 종종 `if` 표현식이나 반복문과 함께 쓰입니다. 예를 들면, 다음의 코드는 array 의 모든 element 들을 안전하게 출력합니다 : 

<!--versetest-->
<!-- 12 -->
```verse
ExampleArray : []int = array{10, 20, 30}
for (Index := 0..ExampleArray.Length - 1):
    if (Element := ExampleArray[Index]):
        Print("{Element} in ExampleArray at index {Index}")
```

위 코드의 결과는 아래와 같습니다.

```
10 in ExampleArray at index 0
20 in ExampleArray at index 1
30 in ExampleArray at index 2
```

Array 는 값이기 때문에, 그것을 "바꾼다" 는 것은 언제나 기존의 array 를 새 array 로 교체하는 것을 의미합니다. `var` 를 살펴보면 이것을 자연스럽게 이해할 수 있습니다. 변수는 재할당 될 수 있기 때문입니다. 예를 들면, array 들을 이어 붙인 뒤, element 를 갱신할 수 있습니다 : 

<!--versetest-->
<!-- 13 -->
```verse
Array1 : []int = array{10, 11, 12}
var Array2 : []int = array{20, 21, 22}
set Array2 = Array1 + Array2 + array{30, 31}
if (set Array2[1] = 77) {}
Array2 = array{10, 77, 12, 20, 21, 22, 30, 31}
```

이 코드를 실행하고 `Array2` 를 iterating[^Iterating] 하면 `10, 77, 12, 20, 21, 22, 30, 31` 가 출력됩니다.

Tuple 은 `+` 와 `+=` 를 이용해서 array 에 직접 쓰일 수 있으며, 이 경우 자동으로 array 로 환됩니다. 이것은 `array{...}` 형태로 감싸지 않고도 여러 element 들을 추가할 수 있는 간결한 방법입니다 :

<!--versetest-->
<!-- 14 -->
```verse
var Values:[]int = array{1, 2, 3}

# Tuple 을 이용한 연장 - 자동으로 array 로 변환됩니다
set Values = Values + (4, 5, 6)

# 축약형 역시 tuple 과 잘 작동합니다
set Values += (7, 8, 9)

Values = array{1, 2, 3, 4, 5, 6, 7, 8, 9}
```

Operator 에 의한 Tuple 의 array 로의 변환은 함수 호출시의 tuple 연장과는 구분됩니다. Operator 를 거치면, tuple 의 element 들은 array 에 개별적인 item 으로써 추가되고, 이것은 애초에 `array{4, 5, 6}` 으로 입력한 것과 같습니다.

표(Table)의 행(rows) 및 열(columns) 와 마찬가지로, Array 는 다중 차원 구조를 구현하기 위해 중첩될 수도 있습니다. 예를 들면, 아래의 코드는 integer 들로 구성된 2차원 4x3 array 를 생성합니다 : 

<!--versetest-->
<!-- 15 -->
```verse
var Counter : int = 0
Example : [][]int =
    for (Row := 0..3):
        for (Column := 0..2):
            set Counter += 1

Example[0] = array{1, 2, 3}
Example[3] = array{10, 11, 12}

# *역자 주*
# 흔히 보는 '표' 로 보자면, 위에서 Row := 0..3 은 각 행의 Header 역할을 하고, Column := 0..2 는 각 열의 Header 역할을 합니다.
# for 표현식은 반복할 때마다 본문의 마지막 표현식이 만들어 내는 결과값을 하나씩 모아 배열로 반환합니다.
# 즉, 본문에서 Counter 라는 변수를 Set 하는 것 이외에도, 그 Set 한 값을 배열의 element 로 만듭니다.
```

이 array 를 시각화 하면 다음과 같습니다

```
Row 0:  1  2  3
Row 1:  4  5  6
Row 2:  7  8  9
Row 3: 10 11 12
```

이 값들에는 index 를 두 개 사용해서 접근할 수 있습니다. 예를 들면, `Example[0][0]` 은 `1` 이고, `Example[0][1]` 은 `2` 이고, `Example[1][0]` 은 `4` 입니다. 중첩적 iteration 을 이용해서 모든 행과 열에 접근할 수 있습니다. Verse 의 array 는 사각형 모양으로 제한되어 있지 않습니다. 각 행은 길이가 다를 수 있고, 들쭉날쭉한 구조를 만들 수 있습니다. 예를 들면 다음과 같습니다 :

<!--versetest-->
<!-- 16 -->
```verse
Example : [][]int =
    for (Row := 0..3):
        for (Column := 0..Row):
            Row * Column

Example[0] = array{0}
Example[3] = array{0, 3, 6, 9}


# *역자 주*
# 위 array 를 시각화 하면 다음과 같습니다
#         Column 0    Column 1    Column 2    Column 3
# Row 0      0         열 없음     열 없음      열 없음
# Row 1      0           1        열 없음      열 없음
# Row 2      0           2           4         열 없음
# Row 3      0           3           6            9
```

위와 같이, 행의 길이가 점차 증가하는 삼각형 모양의 array 를 만들 수 있습니다 : 0 행은 `0` 만을 갖고, 1 행은 `0, 1` 을 갖고, 2 행은 `0, 2, 4` 를 갖고, 3 행은 `0, 3, 6, 9` 를 갖습니다.

Complex initialization[^ComplexInitialization] 과정을 거치는 중첩 array 도 class field[^ClassField] 의 기본값으로 자연스럽게 사용할 수 있습니다 :

<!--versetest-->
<!-- 17 -->
```verse
tile := class:
    Position:tuple(int, int)
    var IsOccupied:logic = false

game_board := class:
    # A 10×10 grid of tiles
    Tiles:[][]tile =
        for (Y := 0..9):
            for (X := 0..9):
                tile{Position := (X, Y)}

    GetTile(X:int, Y:int)<computes><decides>:tile =
        Row := Tiles[Y]
        Row[X]

Board := game_board{}

if (CenterTile := Board.GetTile[5, 5]):
    set CenterTile.IsOccupied = true
```

When you create an empty array with `array{}`, Verse infers the element type from the variable's type annotation:

<!--versetest-->
<!-- 18 -->
```verse
IntArray : []int = array{}       # Empty array of integers
FloatArray : []float = array{}   # Empty array of floats
```

Without a type annotation, the compiler cannot determine what type of array you want, so you must either provide the type explicitly or include at least one element that establishes the type.

Arrays determine their element type from the common supertype of all elements. When you create an array with values of different but related types, Verse finds the most specific type that encompasses all elements:

<!--versetest-->
<!-- 19 -->
```verse
shape := class {}
circle := class(shape) {}
square := class(shape) {}

# The element type is shape, the common supertype of circle and square
Shapes : []shape = array{circle{}, square{}}
Shapes.Length = 2
```

This applies to any type hierarchy, including interfaces. If you mix completely unrelated types, the element type becomes `any`:

<!--versetest-->
<!-- 20 -->
```verse
# Array of comparable - different types sharing comparable in common
DisjointArray : []comparable = array{42, 13.37, true}

# Array of any - different types with no common supertype
AnyArray : []any = array{15.61, "Message", void}
```

### From Tuples to Arrays

Verse provides automatic conversion between tuples and arrays in specific contexts, enabling flexible function calls while maintaining type safety. This conversion is *one-way*: tuples can become arrays, but arrays cannot become tuples.

Tuples can be directly assigned to array variables when all tuple elements are compatible with the array's element type:

<!--versetest-->
<!-- 21 -->
```verse
# Homogeneous tuple to array
X:tuple(int, int) = (1, 2)
Y:[]int = X            # Valid - both elements are int
Y[1] = 2               # Can use as normal array

# Longer tuples work too
NumTuple:tuple(int, int, int, int) = (1, 2, 3, 4)
NumberArray:[]int = NumTuple
NumberArray.Length = 4
```

This conversion creates an array containing all the tuple's elements in order.

The conversion also applies where the two branches of an `if` meet. The type of an `if` is the join of the types of its branches, and when one branch produces a tuple and the other an array, that join is an array of the joined element types. It makes no difference which branch holds the tuple:

<!--versetest-->
<!-- 77 -->
```verse
TupleFirst(Flag:logic):[]int =
    if (Flag?) then (1, 2) else array{3}

ArrayFirst(Flag:logic):[]int =
    if (Flag?) then array{3} else (1, 2)

TupleFirst(true) = array{1, 2}     # the tuple branch, as an array
TupleFirst(false) = array{3}
ArrayFirst(true) = array{3}
ArrayFirst(false) = array{1, 2}
```

When a function has a single array parameter, you can call it with multiple arguments, which automatically form an array. This "variadic-like" syntax provides convenience while keeping the function signature simple:

<!--versetest-->
<!-- 22 -->
```verse
Sum(Values:[]int):int =
    var Total:int = 0
    for (N : Values):
        set Total += N
    Total

Sum(1, 2, 3, 4) = 10      # several arguments form an array
Sum((5, 6)) = 11          # a tuple literal becomes an array
Triple := (10, 20, 30)
Sum(Triple) = 60          # so does a tuple variable
```

Array conversion only succeeds when **all tuple elements are compatible** with the array's element type:

<!--versetest-->
<!-- 23 -->
```verse
entity := class:
    ID:int

player := class(entity):
    Name:string

CountEntities(Entities:[]entity):int = Entities.Length

Hero := player{ID := 1, Name := "Alice"}
Rock := entity{ID := 2}

# Valid - player is a subtype of entity
CountEntities(Hero, Rock) = 2
```

Functions taking `[]any` accept **any tuple**, regardless of element types:

<!--versetest-->
<!-- 24 -->
```verse
GetLength(Items:[]any):int = Items.Length

GetLength(1, 2.0) = 2                  # mixed types
GetLength("a", 42, true) = 3           # different types
GetLength((1, 2.0, "hello")) = 3       # explicit tuple
```

This enables generic functions that work with heterogeneous data.

When tuple elements share a common supertype (via inheritance or interface), they convert to an array of that supertype:

<!--versetest-->
<!-- 25 -->
```verse
identified := interface:
    GetID():int

sword := class(identified):
    GetID<override>():int = 1

shield := class(identified):
    GetID<override>():int = 2

CountItems(Items:[]identified):int = Items.Length

# Valid - both classes implement identified
CountItems(sword{}, shield{}) = 2
```

The compiler finds the most specific common supertype and uses it for the array element type.

Tuple-to-array conversion works with nested structures. A tuple of tuples becomes an array of arrays:

<!--versetest-->
<!-- 26 -->
```verse
ProcessMatrix(Matrix:[][]int):int = Matrix.Length

MatrixData := ((1, 2), (3, 4))
ProcessMatrix(MatrixData) = 2

# Or with explicit nesting
ProcessMatrix((1, 2), (3, 4)) = 2
```

An optional tuple becomes an optional array:

<!--versetest-->
<!-- 27 -->
```verse
ProcessOptional(Items:?[]int)<transacts><decides>:int = Items?[0]

Pair := option{(1, 2)}
ProcessOptional[Pair] = 1
```

And a tuple whose own elements are tuples converts them element by element:

<!--versetest-->
<!-- 28 -->
```verse
ProcessComplex(Data:tuple([]int, int)):int = Data(0).Length

# The first element of the tuple becomes an array
ProcessComplex(((1, 2), 3)) = 2
```

### Array Slicing

Arrays support slicing operations through the `.Slice` method, which extracts a contiguous portion of an array. Slicing is a failable operation—it succeeds only when the indices are valid.

The two-parameter form `Array.Slice[Start, End]` returns elements from index `Start` up to but not including index `End`:

<!--versetest-->
<!-- 29 -->
```verse
NumArray : []int = array{10, 20, 30, 40, 50}
NumArray.Slice[1, 4] = array{20, 30, 40}
```

The one-parameter form `Array.Slice[Start]` returns all elements from `Start` to the end:

<!--versetest
NumArray : []int = array{10, 20, 30, 40, 50}
-->
<!-- 30 -->
```verse
NumArray.Slice[2] = array{30, 40, 50}
```

Slicing fails if indices are negative, out of bounds, or if `Start` is greater than `End`. Creating an empty slice is valid when `Start` equals `End`:

<!--versetest
NumArray:[]int = array{10, 20, 30, 40, 50}
-->
<!-- 31 -->
```verse
NumArray.Slice[2, 2] = array{}     # empty slice: Start equals End
not NumArray.Slice[2, 1]           # Start greater than End
not NumArray.Slice[-1, 2]          # negative index
not NumArray.Slice[0, 10]          # End beyond the array length
```

Slicing also works on strings and character tuples, returning a string:

<!--versetest-->
<!-- 32 -->
```verse
"hello".Slice[1, 4] = "ell"
```

### Array Methods

Arrays provide intrinsic methods for searching, removing, and replacing elements. These operations create new arrays rather than modifying existing ones, maintaining Verse's immutability guarantees.

The `Find()` method searches for the first occurrence of an element and returns its index, or fails if not found. It is available whenever the element type is a subtype of `comparable`:

<!--versetest-->
<!-- 33 -->
```verse
NumArray := array{1, 2, 3, 1, 2, 3}

NumArray.Find[2] = 1           # the index of the first occurrence
not NumArray.Find[0]           # 0 is not in the array

Fruits := array{"Apple", "Orange", "Strawberry"}
Fruits.Find["Strawberry"] = 2
```

`Find()` returns the first found index on success (`int`), or fails if the element was not found, enabling safe handling of missing elements without exceptions or special sentinel values.

`RemoveFirstElement()` removes the first occurrence, and fails if the element is not there:

<!--versetest-->
<!-- 34 -->
```verse
NumArray := array{1, 2, 3, 1, 2, 3}

NumArray.RemoveFirstElement[2] = array{1, 3, 1, 2, 3}
not NumArray.RemoveFirstElement[0]     # element not found
```

`RemoveAllElements()` removes all occurrences:

<!--versetest-->
<!-- 35 -->
```verse
NumArray := array{1, 2, 3, 1, 2, 3}
NumArray.RemoveAllElements(2) = array{1, 3, 1, 3}

# The array comes back unchanged if the element is not found
NumArray.RemoveAllElements(0) = array{1, 2, 3, 1, 2, 3}
```

`Remove()` removes the elements in a half-open index range, from the first index up to but not including the second:

<!--versetest-->
<!-- 36 -->
```verse
NumArray := array{10, 20, 30, 40}

NumArray.Remove[1, 2] = array{10, 30, 40}
not NumArray.Remove[-1, 0]     # negative index
not NumArray.Remove[6, 10]     # out of bounds
```

`ReplaceFirstElement()` replaces the first occurrence:

<!--versetest-->
<!-- 37 -->
```verse
NumArray := array{1, 2, 3, 1, 2, 3}

NumArray.ReplaceFirstElement[2, 99] = array{1, 99, 3, 1, 2, 3}
not NumArray.ReplaceFirstElement[0, 99]    # element not found
```

`ReplaceAllElements()` replaces all occurrences, and cannot fail:

<!--versetest-->
<!-- 38 -->
```verse
NumArray := array{1, 2, 3, 1, 2, 3}
NumArray.ReplaceAllElements(2, 99) = array{1, 99, 3, 1, 99, 3}

# The array comes back unchanged if the element is not found
NumArray.ReplaceAllElements(0, 99) = array{1, 2, 3, 1, 2, 3}
```

`ReplaceElement()` replaces at a specific index:

<!--versetest-->
<!-- 39 -->
```verse
NumArray := array{10, 20, 30, 40}

NumArray.ReplaceElement[1, 99] = array{10, 99, 30, 40}
not NumArray.ReplaceElement[-1, 99]    # negative index
not NumArray.ReplaceElement[10, 99]    # out of bounds
```

`ReplaceAll()` is a pattern-based replacement:

<!--versetest-->
<!-- 40 -->
```verse
NumArray := array{1, 2, 3, 4, 2, 3, 5}
Pattern := array{2, 3}
Replacement := array{99}
Updated := NumArray.ReplaceAll(Pattern, Replacement)
Updated = array{1, 99, 4, 99, 5}

# Works with different length patterns
NumArray2 := array{1, 2, 2, 1, 2, 2, 1}
Updated2 := NumArray2.ReplaceAll(array{2, 2}, array{9, 9, 9})
Updated2 = array{1, 9, 9, 9, 1, 9, 9, 9, 1}

# Strings are []char
SomeMessage := "Hey, this is a string, Hello!"
NewMessage := SomeMessage.ReplaceAll("He", "Apples") # Note: Case sensitive!
NewMessage = "Applesy, this is a string, Applesllo!"
```

`ReplaceAll()` finds contiguous subsequences matching `Pattern` and replaces each with `Replacement`. The replacement can be any length, including empty.

`Insert()` inserts a whole array of elements at a given index, shifting the existing elements right. Inserting at `Length` is valid and appends:

<!--versetest-->
<!-- 41 -->
```verse
NumArray := array{10, 20, 40}

NumArray.Insert[2, array{30}] = array{10, 20, 30, 40}
NumArray.Insert[0, array{5}] = array{5, 10, 20, 40}
NumArray.Insert[NumArray.Length, array{50}] = array{10, 20, 40, 50}

not NumArray.Insert[-1, array{5}]                  # negative index
not NumArray.Insert[NumArray.Length + 1, array{5}] # beyond Length
```

The `Concatenate()` function combines an array of arrays into a single flat array. Thanks to tuple-to-array coercion, you can pass multiple array arguments directly and they are automatically gathered into the array-of-arrays parameter. Unlike the `+` operator which joins exactly two arrays, `Concatenate()` accepts any number of array arguments, and empty arrays simply contribute nothing:

<!--versetest-->
<!-- 42 -->
```verse
# An empty call returns an empty array
Empty:[]int = Concatenate()
Empty = array{}

# A single array, passed as an array-of-arrays
Concatenate(array{array{1, 2, 3}}) = array{1, 2, 3}

# Two arrays, or any number of them
Concatenate(array{1, 2}, array{3, 4}) = array{1, 2, 3, 4}
Concatenate(array{1}, array{2, 3}, array{4}, array{5, 6}) = array{1, 2, 3, 4, 5, 6}

# Empty arrays contribute nothing
Concatenate(array{1, 2}, array{}, array{3}) = array{1, 2, 3}
```

The `+` operator is binary, so joining three arrays with it takes two operations where `Concatenate()` takes one:

<!--versetest-->
<!-- 43 -->
```verse
First := array{1, 2}
Second := array{3, 4}
Third := array{5, 6}

First + Second + Third = Concatenate(First, Second, Third)
```

#### Last

`Last` reads from the end of an array. It is failable, so it must be called with
`[]` in a failure context. `Last[]` is the final element; `Last[N]` counts back
from the end, so `Last[0]` is the last element and `Last[1]` the one before it.

<!--versetest-->
<!-- 44 -->
```verse
Values := array{10, 20, 30}

Values.Last[] = 30       # the last element
Values.Last[2] = 10      # two back from the end
not array{}.Last[]       # fails - the array is empty
not Values.Last[-1]      # fails - negative index
```

Arrays are immutable values; a `var` holding an array can be reassigned, but the array itself never changes in place.

## Maps

Maps are one of the core container types, alongside arrays and optionals. If arrays are ordered sequences indexed by integers, and optionals are the smallest container of all, holding either zero or one value, then Maps generalize both ideas: like arrays, they provide efficient lookup, but instead of being limited to integer indices, they allow any *comparable* type as a key. You can think of a map as an array indexed by arbitrary keys, or as a larger optional that can hold many key–value associations at once.

A map is an immutable associative container that stores zero or more key–value pairs of type `[k]v`, written as `(Key:k, Value:v)`. Maps are the standard way to associate values with other values: you supply a key, and the map returns the value associated with it.

Maps are useful whenever you want to store data that is naturally indexed by something other than an integer position. For example, you might want to store the weights of different objects keyed by their names:

<!--versetest-->
<!-- 45 -->
```verse
var Weights:[string]float = map{
    "ant" => 0.0001,
    "elephant" => 500.0,
    "galaxy" => 500000000000.0
}
```

Every element of a `map{}` literal must be a pair, written `key => value`. A bare value has no key to be stored under, so `map{1}` is a compile error, and so is a literal in which only some elements are pairs, such as `map{1 => 2, 3}`:

<!--versetest
assert_semantic_error(3509):
    BareValue()<transacts>:void =
        Bad := map{1}
assert_semantic_error(3509):
    MixedElements()<transacts>:void =
        Bad := map{1 => 2, 3}
-->
<!-- 78 -->
```verse
Pairs := map{1 => 2, 3 => 4}     # every element is a pair
# Bad := map{1}                  # Error: not a key => value pair
# Bad := map{1 => 2, 3}          # Error: the second element is not a pair
Pairs.Length = 2
```

Looking up a value in a map uses square brackets. The expression succeeds if the key is present and fails if it is not. Lookups are designed to be fast, with amortized *O(1)* time complexity:

<!--versetest
Weights:[string]float = map{"ant" => 0.0001}
-->
<!-- 46 -->
```verse
Weights["ant"] = 0.0001   # succeeds, "ant" is a key of the map
not Weights["car"]        # fails, "car" is not
```

If you want to update a map stored in a variable, you use `set`. This works both for adding a new key–value pair and for changing the value of an existing key. If you try to modify a key that is not present, the operation fails:

<!--versetest-->
<!-- 47 -->
```verse
var Friendliness:[string]int = map{"peach" => 1000}

set Friendliness["pelican"] = 17          # succeeds: adds a new key
set Friendliness["peach"] += 2000         # succeeds: updates an existing key
not (set Friendliness["tomato"] += 1000)  # fails: "tomato" is not a key

Friendliness = map{"peach" => 3000, "pelican" => 17}
```

Every map also carries its size, accessible as the `Length` field:

<!--versetest
Friendliness:[string]int = map{"peach" => 1000, "pelican" => 17}
-->
<!-- 48 -->
```verse
Friendliness.Length = 2         # succeed: the map has 2 entries
```

When constructing a map with duplicate keys, only the last value is kept. This is because a map enforces uniqueness of keys, so earlier entries are silently overwritten:

<!--versetest-->
<!-- 49 -->
```verse
WordCount:[string]int = map{
    "apple" => 0,
    "apple" => 1,
    "apple" => 2
}
WordCount = map{"apple" => 2}
```

Maps can also be iterated over, letting you traverse all key–value pairs exactly in the order they were inserted:

<!--versetest-->
<!-- 50 -->
```verse
ExampleMap:[string]string = map{
    "a" => "apple",
    "b" => "bear",
    "c" => "candy"
}

for (Key -> Value : ExampleMap):
    Print("{Value} in ExampleMap at key {Key}")
```

This produces:

- "apple in ExampleMap at key a"
- "bear in ExampleMap at key b"
- "candy in ExampleMap at key c"

Sometimes you want to remove an entry from a map. Since maps are immutable, "removing" means creating a new map that excludes the given key. For example, here is a function that removes an element from a `[string]int` map:

<!--versetest-->
<!-- 51 -->
```verse
RemoveKeyFromMap(TheMap:[string]int, ToRemove:string):[string]int =
    var NewMap:[string]int = map{}
    for (Key -> Value : TheMap, Key <> ToRemove):
        set NewMap = ConcatenateMaps(NewMap, map{Key => Value})
    return NewMap

RemoveKeyFromMap(map{"a" => 1, "b" => 2}, "a") = map{"b" => 2}
```

Rebuilding the map is the way to remove a key today. A direct form for a map held in a variable, `set M[K] : false`, exists in the compiler but has not been released yet; the [Mutability](05_mutability.md#deleting-keys-from-maps) chapter describes how it behaves.

The key type of a map must belong to the class `comparable`, which guarantees that two keys can be checked for equality. Classes and interfaces without the `<unique>` specifier cannot be used as keys, since their instances do not provide a built-in notion of equality; marked `<unique>`, they can, because identity then supplies the missing equality.

Comparability is necessary but not sufficient. Arrays and maps are both comparable — two arrays can be compared for equality, and so can two maps — yet neither may serve as a map key. The compiler rejects them with "Use of `[]int` as a map key is not yet implemented", the wording promising an eventual lifting of the restriction. The one exception is `string`, which is an array of `char` and is accepted as a key everywhere.

Options, tuples and `struct`s carry no such restriction and nest freely, so an option of an option, or a struct whose fields are themselves structs, makes a perfectly good key. The restriction travels with the array, though: `?[]int` and `tuple(int, []int)` are rejected for the array buried inside them.

These types are comparable, and so can be used as map keys:

- `logic` - boolean values
- `int`, `float`, `rational` - numeric types
- `char`, `char32` - character types
- `string` - text
- Enumerations - custom enum types
- Classes and Interfaces marked with `<unique>`
- `?t` where `t` is a valid key type - optionals
- `tuple(t0, t1, ...)` where every element is a valid key type - tuples
- `struct` types where every field is a valid key type

### Map Key Type Examples

The following examples demonstrate various comparable types used as map keys.

A tuple of comparable elements makes a natural compound key, such as a coordinate pair:

<!--versetest
assert_semantic_error(3502):
    ArrayKeyed:[[]int]string = map{}
assert_semantic_error(3502):
    MapKeyed:[[string]int]string = map{}
assert_semantic_error(3502):
    BuriedArray:[?[]int]string = map{}
-->
<!-- 52 -->
```verse
Grid:[tuple(int, int)]string = map{
    (0, 0) => "origin",
    (1, 0) => "east",
    (0, 1) => "north",
    (-1, 0) => "west"
}
Grid[(1, 0)] = "east"
```

A struct works the same way, and gives the components names:

<!--versetest-->
<!-- 53 -->
```verse
point := struct{X:int, Y:int}
Landmarks:[point]string = map{
    point{X := 0, Y := 0} => "origin",
    point{X := 10, Y := 20} => "tower"
}
Landmarks[point{X := 10, Y := 20}] = "tower"
```

Enumerations are comparable too, which makes them convenient for small fixed key sets:

<!--versetest-->
<!-- 54 -->
```verse
direction := enum{North, South, East, West}
Instructions:[direction]string = map{
    direction.North => "Go up",
    direction.South => "Go down",
    direction.East => "Turn right",
    direction.West => "Turn left"
}
Instructions[direction.East] = "Turn right"
```

Rational keys need a little more care.
Integer division is failable, so a rational cannot be written directly as a map
literal key: failure in map literal keys is not implemented. Bind the keys
first, in a failure context:

<!--versetest-->
<!-- 55 -->
```verse
Half := 1/2
Third := 1/3
Whole := 1/1

Fractions:[rational]string = map{Half => "half", Third => "third", Whole => "whole"}

Fractions[Half] = "half"
Fractions[2/2] = "whole"   # 2/2 and 1/1 are the same key
```

Equivalent rational numbers (like `1/1` and `2/2`) are treated as the same key.

Because `char32` is comparable, any Unicode character can be a key:

<!--versetest-->
<!-- 56 -->
```verse
Translations:[char32]string = map{
    '😀' => "grinning face",
    '你' => "you (Chinese)",
    '好' => "good (Chinese)"
}
Translations['好'] = "good (Chinese)"
```

Even the special float values `NaN` and `Inf` can be used as map keys:

<!--versetest-->
<!-- 57 -->
```verse
SpecialFloats:[float]string = map{
    Inf => "positive infinity",
    -Inf => "negative infinity",
    0.0 => "zero"
}
SpecialFloats[-Inf] = "negative infinity"
```

These types, on the other hand, cannot be used as map keys:

- `false` - the empty type
- `type` - type values themselves
- Function types like `t -> u`
- `subtype(t)` - subtype expressions
- Classes (without `<unique>`)
- Interfaces (without `<unique>`)

Attempting to use a non-comparable type as a key results in a compile-time error.

Like arrays, maps infer their key and value types from the common supertype of all keys and values. When you create a map with mixed but related types, Verse finds the most specific types that encompass all keys and all values:

<!--versetest-->
<!-- 58 -->
```verse
shape := class<unique> {}
circle := class<unique>(shape) {}
square := class<unique>(shape) {}

TheCircle := circle{}
TheSquare := square{}

# The key type is shape, the common supertype of circle and square,
# while the value type remains int
MixedKeyMap : [shape]int = map{TheCircle => 1, TheSquare => 2}
MixedKeyMap[TheCircle] = 1
```

### Ordering and Equality

Maps preserve insertion order, which is significant for both iteration and equality checks. When you insert entries into a map, they maintain the order of insertion. Two maps are equal only if they contain the same key–value pairs **in the same order**:

<!--versetest-->
<!-- 59 -->
```verse
var Scores:[string]int = map{}
set Scores["Alice"] = 100
set Scores["Bob"] = 90
set Scores["Carol"] = 95

# This map equals Scores
Map1 := map{"Alice" => 100, "Bob" => 90, "Carol" => 95}
Scores = Map1

# This map does NOT equal Scores - different order
Map2 := map{"Bob" => 90, "Alice" => 100, "Carol" => 95}
not Scores = Map2
```

When a map literal contains duplicate keys, the last value overwrites earlier values, and the key takes the position of its *last* occurrence rather than its first. Here the key `0` is written before `1` and `2` but ends up after them:

<!--versetest-->
<!-- 60 -->
```verse
Ordered := map{0 => "zero", 1 => "one", 0 => "ZERO", 2 => "two"}

Ordered = map{1 => "one", 0 => "ZERO", 2 => "two"}
not Ordered = map{0 => "ZERO", 1 => "one", 2 => "two"}
```

Iteration over the map will visit entries in their preserved insertion order.

### Empty Map Types

Empty maps can infer their key and value types from context, similar to arrays:

<!--versetest
-->
<!-- 61 -->
```verse
StringToInt : [string]int = map{}  # Empty map with inferred types

var Scores : [string]int = map{}
set Scores = ConcatenateMaps(Scores, map{"Alice" => 100})
```

Without type context, you may need to provide explicit type annotations.

### Variance

Maps are **covariant** in both their key and value types. A map type `[K1]V1` is a subtype of `[K2]V2` when:

- **Keys are covariant**: `K1` is a subtype of `K2` (more specific keys → more general keys)
- **Values are covariant**: `V1` is a subtype of `V2` (more specific values → more general values)

This covariance is necessary because map iteration exposes the key type. When you iterate a map, you receive the actual key objects, which must be safely usable as the declared key type.

While map types are covariant, map lookup operations accept keys that are `comparable` to the key type, which may appear contravariant. This is a convenience for lookups but does not affect the variance of the map type itself.

<!--versetest-->
<!-- 62 -->
```verse
animal := class<unique> {}
dog := class<unique>(animal) {}

# Map types are covariant: a [dog]int can be used as an [animal]int
DogMap : [dog]int = map{dog{} => 1}
AnimalMap : [animal]int = DogMap

# A lookup only needs a key comparable to the map's key type
Rex : dog = dog{}
RexAsAnimal : animal = Rex        # the same dog instance
Ages : [dog]int = map{Rex => 3}

Ages[Rex] = 3                     # lookup with the exact key type
Ages[RexAsAnimal] = 3             # a supertype key works too
```

When modifying a mutable map through `set`, you can only insert keys and values that match the map's declared types:

<!--versetest
assert_semantic_error(3509):
    animal2 := class<unique> {}
    dog2 := class<unique>(animal2) {}
    F()<transacts><decides>:void =
        var M : [dog2]int = map{}
        K2 : dog2 = dog2{}
        K1 : animal2 = K2
        set M[K1] = 2
-->
<!-- 63 -->
```verse
animal := class<unique> {}
dog := class<unique>(animal) {}

var Ages : [dog]int = map{}
Rex : dog = dog{}
RexAsAnimal : animal = Rex

set Ages[Rex] = 1              # valid - exact type match
# set Ages[RexAsAnimal] = 2    # ERROR - cannot use a supertype as a key
```

### Nested Maps

Maps can contain other maps as values, enabling multi-level associations:

<!--versetest-->
<!-- 64 -->
```verse
# Map from strings to maps of ints to strings
NestedMap : [string][int]string = map{
    "numbers" => map{1 => "one", 2 => "two"},
    "letters" => map{0 => "a", 1 => "b"}
}

NestedMap["numbers"][1] = "one"
```

Maps can be used as keys of other maps if all values and keys from it are comparable.

### Concatenating Maps

The `ConcatenateMaps()` function merges two maps into a single map. It takes exactly two maps and combines them into one. When maps contain duplicate keys, values from the **second** map override values from the first:

<!--versetest-->
<!-- 65 -->
```verse
Map1 := map{1 => "one", 2 => "two"}
Map2 := map{3 => "three", 4 => "four"}

Combined := ConcatenateMaps(Map1, Map2)
Combined = map{1 => "one", 2 => "two", 3 => "three", 4 => "four"}

# To merge more than two maps, chain calls
Map3 := map{5 => "five"}
All := ConcatenateMaps(ConcatenateMaps(Map1, Map2), Map3)
All = map{1 => "one", 2 => "two", 3 => "three", 4 => "four", 5 => "five"}
```

When both maps hold the same key, the value from the second one survives:

<!--versetest-->
<!-- 66 -->
```verse
Base := map{1 => "original", 2 => "base"}
Override := map{2 => "updated", 3 => "new"}

Result := ConcatenateMaps(Base, Override)
Result = map{1 => "original", 2 => "updated", 3 => "new"}
# Key 2 was overridden by the later map
```

The right-to-left precedence ensures that later maps take priority, enabling a natural override pattern.

An empty map contributes nothing to the result:

<!--versetest-->
<!-- 67 -->
```verse
FirstMap := map{1 => "a"}
EmptyMap : [int]string = map{}

Combined := ConcatenateMaps(FirstMap, EmptyMap)
Combined = map{1 => "a"}
```

The resulting map type will coerce to the most specific shared type from the input maps:

<!--versetest-->
<!-- 68 -->
```verse
shape := class {}
circle := class(shape) {}
square := class(shape) {}

Circles:[int]circle = map{1 => circle{}}
Squares:[int]square = map{2 => square{}}

# The result takes the common supertype of both value types
Shapes:[int]shape = ConcatenateMaps(Circles, Squares)
Shapes.Length = 2
```

## Weak Maps

The `weak_map` type is a specialized supertype of `map` designed for persistent data storage with weak key references. It behaves similarly to ordinary maps for individual entry access, but deliberately restricts bulk operations. You cannot ask for its length, you cannot iterate over its entries, and you cannot use `ConcatenateMaps`. These restrictions enable efficient weak reference semantics and integration with Verse's persistence system.

A `weak_map` is declared with `weak_map(k,v)` and can be initialized from an ordinary `map{}`. Updating and accessing individual entries works the same way as regular maps:

<!--versetest-->
<!-- 69 -->
```verse
var MyWeakMap:weak_map(int,int) = map{}

set MyWeakMap[0] = 1
MyWeakMap[0] = 1              # the entry is there

set MyWeakMap = map{0 => 2}   # reassignment still works (for local variables)
MyWeakMap[0] = 2
```

Because `weak_map` is a supertype of `map`, you can assign regular maps to weak_map variables when needed, but you lose the ability to count or iterate once you are working with a weak map.

### Restrictions

Bulk operations are what a `weak_map` gives up. There is no `Length` property, no iteration, no coercion to `comparable`, and no way to join one with a regular map to produce a regular map. Looking up a single key still works:

<!--versetest
assert_semantic_error(3506):
    G()<transacts>:void =
        var W:weak_map(int,int) = map{1 => 2}
        Size := W.Length
assert_semantic_error(3524):
    H()<transacts>:void =
        var W:weak_map(int,int) = map{1 => 2}
        for (Entry : W) {}
assert_semantic_error(3509):
    I()<transacts>:void =
        var W:weak_map(int,int) = map{1 => 2}
        C:comparable = W
assert_semantic_error(3509):
    J()<transacts><decides>:void =
        var W:weak_map(int,int) = map{1 => 2}
        Joined:[int]int = if (true?) then W else map{3 => 4}
-->
<!-- 70 -->
```verse
var MyWeakMap:weak_map(int,int) = map{1 => 2}

MyWeakMap[1] = 2                 # individual lookup works

# ERROR: MyWeakMap.Length                            - no Length
# ERROR: for (Entry : MyWeakMap) {}                  - no iteration
# ERROR: Comparable:comparable = MyWeakMap           - not comparable
# ERROR: Joined:[int]int = if (true?) then MyWeakMap else map{3 => 4}
```

### Module-Scoped weak_map Variables

When using `weak_map` as a module-scoped variable (for persistent data), there are additional restrictions. The complete map can neither be read nor replaced, while reading and writing one entry at a time is allowed:

<!--versetest
assert_semantic_error(3502):
    k85 := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key>{}
    M85 := module:
        var Scores:weak_map(k85, int) = map{}
        GetAll()<transacts>:weak_map(k85, int) = Scores
assert_semantic_error(3502):
    k86 := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key>{}
    M86 := module:
        var Scores:weak_map(k86, int) = map{}
        Reset()<transacts>:void =
            set Scores = map{}
-->
<!-- 71 -->
```verse
scoreboard := module:
    var Scores:weak_map(persistent_key, int) = map{}

    # OK: read one entry
    GetScore(Key:persistent_key)<transacts>:int =
        if (Score := Scores[Key]) then Score else 0

    # OK: write one entry
    SetScore(Key:persistent_key, Score:int)<transacts><decides>:void =
        set Scores[Key] = Score

    # ERROR: GetAll()<transacts>:weak_map(persistent_key, int) = Scores
    # ERROR: Reset()<transacts>:void = set Scores = map{}
```

These restrictions exist because module-scoped weak_maps integrate with the persistence system, which only tracks individual entry updates, not complete map replacements.

Removing an entry is not among the permitted operations either. The unreleased key-removal form `set M[K] : false`, described in the [Mutability](05_mutability.md#deleting-keys-from-maps) chapter, is rejected on a module-scoped `weak_map`, and likewise on a map stored as a value inside one. A `weak_map` held in a local variable or in a `var` field of a class accepts it.

<!--versetest
assert_semantic_error(3552):
    wm_key := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key> {}
    wm_value := struct<persistable> {}
    var Data:weak_map(wm_key, wm_value) = map{}
    FWeak()<transacts><decides>:void =
        Key1:wm_key = wm_key{}
        set Data[Key1] : false
assert_semantic_error(3552):
    wm_nested_key := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key> {}
    var NestedData:weak_map(wm_nested_key, [int]int) = map{}
    FWeakNested()<transacts><decides>:void =
        Key1:wm_nested_key = wm_nested_key{}
        set NestedData[Key1][1] : false
-->
<!-- 79 -->
```verse
registry := class:
    var Names:weak_map(int, string) = map{1 => "one", 2 => "two"}

var Local:weak_map(int, string) = map{1 => "one", 2 => "two"}
set Local[1] : false              # allowed: Local is not module-scoped
not Local[1]
Local[2] = "two"

Registry := registry{}
set Registry.Names[2] : false     # allowed: a var field of an object
not Registry.Names[2]
Registry.Names[1] = "one"
```

For module-scoped `var weak_map` variables, both key and value types have strict requirements. The key type must carry the `<module_scoped_var_weak_map_key>` specifier:

<!--versetest
assert_semantic_error(3502):
    plain88 := class<unique><allocates><computes>{}
    M88 := module:
        var InvalidData:weak_map(plain88, int) = map{}
-->
<!-- 72 -->
```verse
# A valid key type carries <module_scoped_var_weak_map_key>
badge_key := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key> {}

# A plain class does not
plain_class := class<unique><allocates><computes> {}

badges := module:
    var Badges:weak_map(badge_key, int) = map{}

    # ERROR: var Invalid:weak_map(plain_class, int) = map{}
```

The value type must be persistable:

<!--versetest
assert_semantic_error(3502):
    k89 := class<unique><allocates><computes><persistent><module_scoped_var_weak_map_key>{}
    plain89 := struct:
        Value:int
    M89 := module:
        var InvalidData:weak_map(k89, plain89) = map{}
-->
<!-- 73 -->
```verse
# A persistable value type
saved_score := struct<persistable>:
    Value:int

# A plain struct is not persistable
plain_score := struct:
    Value:int

scores := module:
    var Scores:weak_map(persistent_key, saved_score) = map{}

    # ERROR: var Invalid:weak_map(persistent_key, plain_score) = map{}
```

Common key types that satisfy the requirements:

- **`player`** - The standard key type for player-specific data
- **`persistent_key`** - Custom persistent keys with validity tracking
- **`session_key`** - Transient keys that do not persist across sessions

### Covariance

The `weak_map` type is **covariant** in its key type, meaning you can use a weak_map with a subclass key type where a parent class key type is expected. The same covariance lets a regular map be assigned to a weak_map with a compatible key type:

<!--versetest
assert_semantic_error(3509):
    b2 := class<unique> {}
    d2 := class(b2) {}
    v2 := struct {}
    Mk():weak_map(d2, v2) = map{}
    G():void =
        BM:weak_map(b2, v2) = Mk()
        DM:weak_map(d2, v2) = BM
-->
<!-- 74 -->
```verse
base_class := class<unique> {}
derived_class := class(base_class) {}

value_struct := struct {}

CreateDerivedMap():weak_map(derived_class, value_struct) =
    map{}

# OK: weak_map is covariant in key type
BaseMap:weak_map(base_class, value_struct) = CreateDerivedMap()

# ERROR: DerivedMap:weak_map(derived_class, value_struct) = BaseMap

# A regular map converts to a weak_map with a covariant key too
DerivedKey := derived_class{}
RegularMap:[derived_class]value_struct = map{DerivedKey => value_struct{}}
WeakMap:weak_map(base_class, value_struct) = RegularMap
```

### Updating Stored Values

A persistable value type cannot have `var` fields, so there is no way to update one field of a stored struct in place. What you can do is replace the whole value, or reach through it with an index when the value is itself a container:

<!-- 75 -->
```verse
inventory := module:
    var Items:weak_map(persistent_key, []int) = map{}

    Restock(Key:persistent_key)<transacts><decides>:void =
        set Items[Key] = array{1, 2, 3}    # replace the whole value
        set Items[Key][0] = 99             # update one element inside it
```

### Transaction and Rollback Semantics

Like all mutable state in Verse, `weak_map` updates participate in transaction semantics. If a `<decides>` expression fails, all changes are rolled back:

<!-- 76 -->
```verse
var GameData:weak_map(int,int) = map{}

AttemptUpdate()<transacts>:void =
    if:
        set GameData[1] = 100
        set GameData[2] = 200
        false?              # the transaction fails here

AttemptUpdate()
not GameData[1]             # both updates were rolled back
not GameData[2]
```

This applies to complete map replacements (for local variables), individual entries, and updates that reach inside a stored value.


[^AdHocErorrCodes]: 오류나 실패 상황을 처리하기 위해 개발자가 임의로 정해 놓은 오류 코드들을 말합니다.
[^SpecialValues]: 일반적인 데이터 값과 별도로, 특정 상황을 나타내기 위해 예약하거나 약속한 값을 말합니다. 예를 들어, if 문을 이용한 index 조회에서 return 값으로 지정된 -1 은 그러한 index 가 없음을 나타내기 위해 관례적으로 사용하는 special value 입니다.
[^Field]: 필드. 값을 담는 자리를 말합니다. 예를 들어, Tuple1 := (1, 2, 3) 에서는 총 3 개의 field 가 있고, 각각 1, 2, 3 이라는 값이 배정되어 있습니다.
[^Overhead]: 간접비. 본래 작업(데이터 전송, 함수 실행 등) 외에 그 작업을 처리, 보호, 관리하느라 추가로 드는 시간, 메모리, 대역폭, CPU 비용을 말합니다.
[^StructuredConcurrency]: 구조적 동시성. 동시에 실행되는 작업들의 생명주기를 구조적으로 관리하는 프로그래밍 방식을 말합니다. 예를 들어 연산 A, B, C 가 있는 경우, 순차적 프로그래밍 방식에서는 A 연산이 끝난 다음 B 를, B 연산이 끝난 다음 C 를 연산하고, C 연산이 끝나는 순간 결과를 냅니다. 이와 달리, 동시성이 확보된 프로그래밍 방식에서는 A, B, C 를 모두 동시에 연산하고, 가장 마지막에 연산이 종료된 순간 결과를 냅니다. 구조적 동시성 프로그래밍 방식에서는 이들 연산의 부모 역할을 맡은 작업이 그들 하위 작업들을 반영한 결과를 관리합니다.
[^Iterating]: 순회. 배열이나 컬렉션의 요소를 하나씩 차례대로 순회하면서 접근하는 것을 의미합니다.
[^ComplexInitialization]: 초기값을 지정하는 과정이 단순한 값 하나를 대입하는 것보다 복잡한 경우를 말합니다. var Counter : int = 10 와 같은 단순환 초기화와 달리, 중첩 array 를 초기화 하는 것과 같이 여러 요소와 구조를 조합해서 초기값을 만드는 경우를 예로 들 수 있습니다.
[^ClassField]: 클래스 필드. 클래스 내부에 선언된 변수나 데이터를 의미합니다.
