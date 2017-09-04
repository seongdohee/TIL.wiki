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

1-1. let

<h2>1-1. let</h2>

### ECMAScript 6 이전의 변수 ###
- `var` 키워드로 변수를 선언한다.
- 선언되지 않은 변수에 값을 할당하려하면, 암묵적으로 전역변수가 선언된다.
- **블록 단위의 유효 범위는 없다.** -> <u>지역 변수는 함수 전체에 걸쳐서 정의된다.</u>