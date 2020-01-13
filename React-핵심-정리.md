# Reat
- `Virtual DOM`을 사용해서 DOM 조작 비용을 최소화 한다.
- 단방향 데이터 흐름을 따른다.
- UI 구성 요소를 재사용 할 수 있도록 컴포넌트로 개발한다.

## State
컴포넌트내에서 사용하는 상태값. state가 소유하고 설정한 컴포넌트 이외에는 어떠한 컴포넌트에도 접근할 수 없기 때문에 로컬 캡슐화로 불린다. 시간이 지남에 따라 변경될 수 있는 상태에 대해서만 state로 사용해야 한다. state를 업데이트 하려면 반드시 `setState`를 이용해야한다. `setState`에 의한 업데이트만 re-render가 발생한다. (render 호출) 비동기로 실행되기 때문에 콜백 사용을 권장한다.

## Props
외부(부모 컴포넌트 or `Redux` Store)로 부터 받은 데이터. Props는 읽기 전용으로, 수정해서는 안된다.

## Component
- Function Component: Props를 받을 수 있고, `React Element`를 반환하는 순수 함수
- Class Component: ES6의 Class문법으로 Component를 정의. 
- Pure Component: Class Component와 비슷하다. `shouldComponentUpdate`가 내부적으로 구현되어있다. props와 state가 변경될 때 얕은 검사 (원시 타입: 값 비교, 오브젝트 타입: 참조값 비교) 변동이 있을 때만 `render`를 호출한다.

## CC vs FC
함수형 컴포넌트는 렌더링 된 값들을 고정시킨다. 기본적으로 props는 읽기전용이지만, `클래스 컴포넌트`에서 this는 조작 가능하다.(여기서 말하는 조작은 개발자에 의한 조작이 아닌, props의 업데이트에 따른 컴포넌트 단의 조작) React가 시간에 지남에 따라 이를 변경하기 때문에 `render`나 라이프사이클에서 변경된 값을 가져올 수 있는 것이다. 따라서 요청이 진행되고 있는 상황에서 클래스 컴포넌트가 다시 렌더링 된다면 `this.props` 또한 바뀐다. 

## 리스트와 key
`React`가 어떤 항목을 변경할 지 식별하기 위해 사용한다. key가 없다면, DOM 업데이트 시 성능 저하가 우려된다. (ex. 리스트에서 첫번째로 요소가 추가되었을 때, 첫번째 요소 비교 후 모든 자식을 변경할 것이다. key가 있다면, key값 비교 후 변경된 것만 업데이트 한다.)

## Ref
element에 직접 접근할 때 사용

## Virtual DOM
- in-memory 상의 Real DOM
- Real DOM 조작의 비효율성으로 인해 고안됨 (`repaint`, `reflow`)
- Virtual DOM을 사용하면 Real DOM의 API를 사용하지 않고, 메모리상의 DOM을 조작한다. 실제로 Real DOM에 적용할 때는 이전 DOM과 비교화여 변경된 부분만 업데이트 하게 된다.

## HOC (High Order Component)
컴포넌트를 인자로 받아서 새로운 컴포넌트를 return하는 고차함수. 주로 코드 재사용을 위해 사용한다.

