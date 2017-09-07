1. [grammar](#grammar)
2. library
3. iterator
4. asysnc programming
5. reflect API
6. proxy
7. class
8. module

<h1 id="grammar">1. Grammar</h1>

자바스크립트는 다른 언어에 비해 상수, 스코프 변수 선언, 배열에서 데이터 추출, 함수 선언 구문 등 여러 구문 요소가 뒤떨어져 있다. `ECMAScript 6` 에서 이러한 보안된 구문의 특징을 알아본다.

[1-1](#let). let  
[1-2](#const). const  
[1-3](#parameter). 파라미터 기본값  
[1-4](#opener). 펼침 연산자  
[1-5](#rest). 나머지 파라미터  
[1-6](#assign). 해체 할당

<h2 id="let">1-1. let</h2>

### ECMAScript 6 이전의 변수 ###
- `var` 키워드로 변수를 선언한다. (함수 스코프 변수)
- 선언되지 않은 변수에 값을 할당하면, 암묵적으로 전역변수가 선언된다.
- **블록 단위의 유효 범위는 없다.** -> <u>지역 변수는 함수 전체에 걸쳐서 정의된다.</u>

### 블록 스코프 변수 선언 ###
- `let` 키워드로 변수를 선언한다.
- 함수 밖에 선언하면 `var` 처럼 전역 접근할 수 있다.
- 블록 안에 선언하면 자신을 정의한 블록, 또는 그 하위 블록에서만 접근 가능하다.

> **`var`와 `let`중 어떤것을 사용해야 할까?**  
ES6를 사용하고 있다면, `let` 사용을 권장한다. 스코프 혼동 및 버그를 일으킬 확률이 낮아진다.

<h2 id="const">1-2. const</h2>

### ECMAScript 6 이전의 상수 ###
- 네이밍 룰을 통해 상수를 암시한다. -> <u>시스템적인 제약이 없으므로 완전한 상수 X</u>
``` javascript
var PI_VALUE = 3.14;    // 상수는 대문자 + _ 의 조합으로 선언하는 네이밍 룰 사용

PI_VALUE = 0;           // 하지만 시스템적인 제약이 없으므로 값을 바꿀 수 있다.

console.log(PI_VALUE);  // print 0
```

### 블록 스코프 상수 선언 ###
- `const` 키워드를 통해 변수를 선언한다.
- `const` 키워드로 선언된 변수는 읽기 전용 변수, 즉 값을 변경할 수 없는 **상수**가 된다.
- `const`는 블록 스코프 변수로 `let`으로 선언한 스코프 규칙과 같다.

### 상수를 통한 객체 잠조 ###
- 변수에 객체를 할당하면 **참조값**이 저장된다.
- 상수에 객체를 할당하면 해당 객체는 **가변** 상태이다. -> <u>참조값은 불변이지만 객체 자신은 변경될 수 있다.</u>
```javascript
const a = {name: "민호"};
console.log(a.name);          // print 민호

a.name = "수지";               // 상수에 할당한 참조값이 아닌 객체를 변경하는 것으로, 에러가 발생하지 않음
console.log(a.name);          // print 수지

a = {};                       // 참조값 변경으로 읽기전용 에러 발생
```

<h2 id="parameter">1-3. 파라미터 기본값</h2>

- 함수가 파라미터 값을 받지 못할 때 기본값을 지정한다.

```javascript
function myFunction(x = 1, y = 2, z = 3){
    return x + y + z;
}

console.log(myFunction());     // print 6
```

- 기본값 자리에 표현식을 사용할 수 있다.
```javascript
function myFunction(x = 1, y = 2, z = 1 + 2){
    return x + y + z;
}

console.log(myFunction());     // print 6
```

<h2 id="opener">1-4. 펼침 연산자</h2>

- 이터러블 객체를 개별값으로 나누는 펼침 연산자는 `...`로 표기한다.
- 보통 이터러블 객체를 여러 함수 인자로 펼치는 대 사용한다.

> 이터러블은 ES6 이터러블 규약에 따라 값을 여럿 가지며 개별 값을 순회 가능한 객체이다.

```javascript
function myFunction(a, b){
 return a + b;
}

let data = [1, 4];

console.log(myFunction(...data));        // print 5;
```
> 펼침 연산자는 `apply()` 메소드를 호출하지 않는다. 실행 결과는 펼침 연산자와 같다.

### 배열 값을 다른 배열의 일부로 만들기
- 펼침 연산자로 배열 값을 다른 배열에 부분 편입할 수 있다.

``` javascript
let array1 = [2, 3, 4];
let array2 = [1, ...array1, 5, 6, 7];

console.log(array2);                    // print 1, 2, 3, 4, 5, 6, 7
```

### 배열 값을 다른 배열에 밀어 넣기
- 배열 끝부분에 다른 배열을 통째로 밀어 넣을 수 있다.

``` javascript
let array1 = [2, 3, 4];
let array2 = [1];

array2.push(...array1);

console.log(array2);                   // print 1, 2, 3, 4
```

### 여러 배열 펼침
- 여러 배열을 한 줄의 표현식으로 펼칠 수 있다.
```javascript
let array1 = [1];
let array2 = [2];
let array3 = [...array1, ...array2, ..[3, 4]];

function myFuntion(a, b, c, d, e){
    return a + b + c + d + e;
}

console.log(myFunction(...array3, ...array4))      // print 15
```

<h2 id="rest">1-5. 나머지 파라미터</h2>

- 함수의 마지막 파라미터 앞에 `...`을 붙여 사용한다.
- 개수가 가변적인 함수 인자를 포착하는 용도로 사용한다.
- <u>나머지 파라미터는 그 자체가 배열이다.</u>

```javascript
function myFunction(a, b, ...args){
    console.log(ars);
}

myFunction(1, 2, 3, 4, 5);        // print 3, 4, 5
```

<h2 id="assign">1-6. 해체 할당</h2>

- 이터러블이나 객체의 값을 배열이나 객체 생성자 리터럴과 비슷한 구문으로 변수에 할당하는 표현식이다.

### 배열 해체 할당

- 이터러블 객체에서 값을 추출하여 변수에 할당한다.

### 객체 해체 할당