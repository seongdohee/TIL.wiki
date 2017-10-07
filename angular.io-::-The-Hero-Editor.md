# The Hero Editor
## 로컬 개발 구성

[설치 안내](https://angular.io/guide/setup)에 따라 `angular-tour-of-heroes` 라는 새 프로젝트를 생성합니다.
파일 구조는 다음과 같습니다.

```
angular-tour-of-heroes
│
├ src
│ ├ app
│ │ ├ app.component.ts
│ │ └ app.module.ts
│ │
│ ├ main.ts 
│ ├ index.html
│ ├ styles.css
│ ├ systemjs.config.js
│ └ tsconfig.json
│ 
├ node_modules ...
└ package.json
```
이 페이지를 완료하면 이 앱은 [live example](https://embed.plnkr.co/?show=preview) / [download example](https://angular.io/generated/zips/toh-pt1/toh-pt1.zip) 처럼 보일 것입니다.

## 앱 컴파일 및 실행

터미널 창에서 다음 명령을 입력하십시오.
```
npm start
```
이 명령어는 `watch mode`에서 TypeScript 컴파일러를 실행하고 코드가 변경되면 자동으로 재컴파일합니다. 동시에, 앱을 실행하고 브라우저를 새로고침합니다.

브라우저를 새로고침하거나 재컴파일 하기 위해 잠시 멈추지 않고도 Tour of Heroes를 계속 개발할 수 있습니다.

## 히어로 표시하기

`AppComponent`에 두 개의 프로퍼티를 추가합니다. 앱 이름의 title 프로퍼티와 히어로 속성인 "Windstorm"이라는 프로퍼티 입니다.

```
app.component.ts (AppComponent class)
```
```javascript 
export class AppComponent {
  title = 'Tour of Heroes';
  hero = 'Windstorm';
}
```

이제 @Component 어노테이션

```
app.component.ts (@Component)
```
```javascript
template: `<h1>{{title}}</h1><h2>{{hero}} details!</h2>`
```

브라우저가 새로고침 되고, 제목과 히어로 이름이 표시됩니다.

중괄호 두개(`{{ }}`)는 Angular의 보간법 입니다. 이 보간법은 HTML 헤더 태그 안에 컴포넌트의 제목 및 히어로 프로퍼티 값을 문자열로 표시합니다.
> 보간에 대한 자세한 내용은 [Displaying Data](https://angular.io/guide/displaying-data)를 참조하십시오.

### 히어로 객체

히어로는 더 많은 프로퍼티들을 필요로 합니다. 히어로를 리터럴 문자열에서 클래스로 변환하십시오.

id, name 프로퍼티를 사용하여 히어로 클래스를 만듭니다. `app.component.ts` 파일 맨 상단의 import문 바로 아래에 다음과 같은 프로퍼티를 추가하십시오.

```
src/app/app.component.ts (Hero class) 
```
```javascript
export class Hero {
  id: number;
  name: string;
}
```

`AppComponent ` 클래스에서 히어로 프로퍼티를 Hero 타입으로 리펙토링 한 다음, id를 1, 이름을 Windstorm으로 초기화합니다.

```
src/app/app.component.ts (hero property)
```
```javascript
hero: Hero = {
  id: 1,
  name: 'Windstorm'
};
```

히어로를 문자열에서 객체로 수정했으므로, 히어로 객체의 `name` 프로퍼티를 참조하도록 템플릿 바인딩 부분을 업데이트 하십시오.

```
src/app/app.component.ts
```
```javascript
template: `<h1>{{title}}</h1><h2>{{hero.name}} details!</h2>`
```

### 여러 줄의 템플릿 문자열 HTML 추가하기

모든 히어로의 속성을 표시하려면, 히어로의 `id` 프로퍼티를 위한 `<div>` 태그를 추가하고, `name` 프로퍼티를 위한 다른 `<div>` 태그를 추가합니다. 템플릿을 읽을 수 있게 유지하려면, 각 `<div>`를 자체 행(template)에 작성하십시오.

ES2015 및 TypeScript의 템플릿 리터럴 기능으로, 템플릿에 역 따옴표를 사용하여 `<h1>`, `<h2>` 및 `<div>` 요소를 각 행에 배치 할 수 있습니다. 더 자세한 내용은 [Template literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)를 참고하십시오.

```
app.component.ts (AppComponent's template)
```
```javascript
template: `
  <h1>{{title}}</h1>
  <h2>{{hero.name}} details!</h2>
  <div><label>id: </label>{{hero.id}}</div>
  <div><label>name: </label>{{hero.name}}</div>
  `
```

## 히어로 이름 편집

사용자가 `<input>` 에서 히어로 이름을 편집할 수 있어야 합니다. `<input>`은 히어로 `name` 프로퍼티를 표시하고 사용자가 입력할 때 입력 값을 업데이트 해야 합니다. 

`<input>` 엘리먼트와 `hero.name` 프로퍼티 사이에는 양방향 바인딩이 필요합니다.

### 양방향 바인딩

템플릿에서 히어로 이름을 다음과 같이 리펙토링 합니다.

```
src/app/app.component.ts
```
```HTML
<div>
  <label>name: </label>
  <input [(ngModel)]="hero.name" placeholder="name">
</div>
```

[`[(ngModel)]`](https://angular.io/api/forms/NgControlStatus) 은 `hero.name` 프로퍼티를 input 엘리먼트에 바인딩하는 Angular 구문입니다. 데이터는 프로퍼티로부터 input 엘리먼트로, input 엘리먼트로부터 프로퍼티로 *양방향*으로 흐릅니다.

유감스럽게도, 이와 같은 소스 변경 이후에 앱이 즉시 중단됩니다. 브라우저 콘솔을 살펴보면, "`ngModel` ... isn't a known property of `input`." 라는 경고 메세지를 확인할 수 있습니다.

[`NgModel`](https://angular.io/api/forms/NgModel)은 유효한 Angular 지시문이지만, 기본값으로 사용할 수 없습니다. 선택적으로 [`FormsModule`](https://angular.io/api/forms/FormsModule)에 속합니다. 해당 모듈을 사용하도록 사전 동의 해야합니다.


### *FormsModule* 불러오기

`app.module.ts` 파일을 열고 `@angular/forms` 라이브러리로부터 [`FormsModule`](https://angular.io/api/forms/FormsModule)을 import 합니다. 그런 다음 [`@NgModule`](https://angular.io/api/core/NgModule) 메타데이터의 `improts` 배열에 [`FormsModule`](https://angular.io/api/forms/FormsModule)을 추가합니다. 이 배열에는 앱이 사용하는 외부 모듈이 들어있습니다.

업데이트된 `AppModule`은 다음과 같습니다.

```
app.module.ts (FormsModule import)
```
```javascript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule }   from '@angular/forms'; // <-- NgModel lives here

import { AppComponent }  from './app.component';

@NgModule({
  imports: [
    BrowserModule,
    FormsModule // <-- import the FormsModule before binding with [(ngModel)]
  ],
  declarations: [
    AppComponent
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```
> [`Forms`](https://angular.io/guide/forms) 가이드의 [`FormsModule`](https://angular.io/api/forms/FormsModule)에 대한 [`Two-way data binding with ngModel`](https://angular.io/guide/forms#ngModel) 부분과 [`Template Syntax`](https://angular.io/guide/template-syntax) 가이드의 [`ngModel`](https://angular.io/api/forms/NgControlStatus)에 대한 [`Two-way binding with NgModel`](https://angular.io/guide/template-syntax#ngModel) 부분을 자세히 읽어보십시오.
 
브라우저를 새로고침 되면, 앱이 다시 작동해야 합니다. 히어로의 이름을 수정하고 input 엘리먼트 위의 `<h2>`에 변경된 내용을 바로 볼 수 있습니다.

## 요약

- Tour of Heroes 앱은 `Hero` 객체의 프로퍼티들과 앱의 타이틀을 표시하는 이중 중괄호 보간법(단방향 데이터 바인딩 타입)을 사용합니다.
- ES2015의 템플릿 리터럴을 사용하여 다중 행 템플릿을 작성, 읽을 수 있게 만들었습니다.
- [`ngModel`](https://angular.io/api/forms/NgControlStatus) 지시자를 `<input>`엘리먼트에 사용하여 양방향 데이터 바인딩을 추가하였습니다. 이 바인딩은 히어로의 이름을 표시하고 사용자가 수정할 수 있도록 합니다.
- [`ngModel`](https://angular.io/api/forms/NgControlStatus) 지시자는 `hero.name`가 바인딩된 다른 모든곳에 변경 내용을 전파합니다.

앱은 [live example](https://angular.io/generated/live-examples/toh-pt1/eplnkr.html)/[download example](https://angular.io/generated/zips/toh-pt1/toh-pt1.zip) 처럼 보일 것입니다.

완성된 `app.component.ts`은 다음과 같습니다.

```javascript
import { Component } from '@angular/core';

export class Hero {
  id: number;
  name: string;
}

@Component({
  selector: 'my-app',
  template: `
    <h1>{{title}}</h1>
    <h2>{{hero.name}} details!</h2>
    <div><label>id: </label>{{hero.id}}</div>
    <div>
      <label>name: </label>
      <input [(ngModel)]="hero.name" placeholder="name">
    </div>
    `
})
export class AppComponent {
  title = 'Tour of Heroes';
  hero: Hero = {
    id: 1,
    name: 'Windstorm'
  };
}
```

## 다음 장에서는?

[다음 장](https://github.com/seongdohee/TIL/wiki/angular.io-::-Master-Detail)에서는 앱에 히어로들의 목록 표시 기능을 개발할 것입니다. 사용자가 영웅들을 선택하고 상세 정보를 표시할 수도 있습니다. 목록을 검색하여 템플릿에 바인딩하는 방법에 대해서 자세히 배울 것입니다.
