# Master/Detail

이 페이지에서는, Tour of Heroes 앱에 히어로의 목록 표시 기능을 확장하고, 사용자가 히어로를 선택하고 상세 정보를 볼 수 있도록 할 것입니다.

이 페이지를 완료했을 때, 앱은 [live example](https://angular.io/generated/live-examples/toh-pt2/eplnkr.html)/[download example](https://angular.io/generated/zips/toh-pt2/toh-pt2.zip)과 같이 보일 것입니다.

## 시작하기 전에

이 튜토리얼을 계속하기 전에, [The Hero Editor](https://angular.io/tutorial/toh-pt1) 튜토리얼 진행 후 다음과 같은 구조가 있는지 확인하십시오. 구조가 다음과 같지않다면, [The Hero Editor](https://angular.io/tutorial/toh-pt1) 튜토리얼로 돌아가 무엇을 놓쳤는지 확인하십시오.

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

## 앱 컴파일 및 실행

터미널 창에서 다음 명령을 입력하십시오.
```
npm start
```
이 명령어는 `watch mode`에서 TypeScript 컴파일러를 실행하고 코드가 변경되면 자동으로 재컴파일합니다. 동시에, 앱을 실행하고 브라우저를 새로고침합니다.

브라우저를 새로고침하거나 재컴파일 하기 위해 잠시 멈추지 않고도 Tour of Heroes를 계속 개발할 수 있습니다.

## 히어로 목록 표시하기

히어로 목록을 표시하려면, 템플릿에 히어로들을 추가하십시오.

### 히어로 생성

10개의 히어로 배열을 생성합니다.
```
src/app/app.component.ts (hero array)
```
```javascript
const HEROES: Hero[] = [
  { id: 11, name: 'Mr. Nice' },
  { id: 12, name: 'Narco' },
  { id: 13, name: 'Bombasto' },
  { id: 14, name: 'Celeritas' },
  { id: 15, name: 'Magneta' },
  { id: 16, name: 'RubberMan' },
  { id: 17, name: 'Dynama' },
  { id: 18, name: 'Dr IQ' },
  { id: 19, name: 'Magma' },
  { id: 20, name: 'Tornado' }
];
```
`HEROES` 배열은 이전 페이지에서 정의한 클래스의`hero` 클래스 타입입니다. 결국 이 앱은 웹 서비스로부터 히어로 목록을 가져올 것이지만, 지금은 mock data의 히어로를 표시할 수 있습니다.

### 히어로 노출
바인딩을 위한 public한 프로퍼티를 `AppComponent`에 생성합니다.
```
app.component.ts (hero array property)
```
```javascript
heroes = HEROES;
```
`heroes`의 타입은 Typescript가 `HEROES` 배열에서 유추할 수 있기 때문에 정의하지 않았습니다.

> 궁극적으로 히어로의 이름 데이터는 데이터 서비스로부터 올 것이기 때문에 히어로 데이터는 클래스 구현과 분리되어 있습니다.

### 템플릿에 히어로 이름 표시

정렬되지 않은 목록에 히어로의 이름을 표시하려면, 제목과 히어로 상세 정보 사이에 다음 HTML 코드를 삽입하십시오.
```
app.component.ts (heroes template)
```
```html
<h2>My Heroes</h2>
<ul class="heroes">
  <li>
    <!-- each hero goes here -->
  </li>
</ul>
```
### ngFor를 사용한 히어로 목록 나열

목표는 템플릿에 컴포넌트의 히어로 배열을 바인딩하고, 반복하여 개별적으로 표시하는 것입니다.

`*ngFor` 내장 지시자를 추가하여 `<li>` 태그를 수정하십시오. 
```
app.component.ts (ngFor)
```
```html
<li *ngFor="let hero of heroes">
```

> `ngFor`의 (`*`) 접두어는 이 구문의 중요한 부분입니다. 이것은 `<li>` 엘리먼트와 그 하위 엘리먼트가 마스터 템플릿을 구성함을 나타냅니다.<br/><br/>`ngFor` 지시자는 컴포넌트의 `heros`배열을 루프 돌면서 각 히어로의 템플릿 인스턴스를 렌더링합니다.<br/><br/> `let hero` 코드 부분은 루프 돌 때마다 현재 히어로 아이템을 보유하는 템플릿 입력 변수로 인식합니다. 템플릿 내에서 이 변수를 참조하여 현재 히어로 프로퍼티에 접근할 수 있습니다.<br/><br/>`ngFor`에 대한 [Displaying Data](https://angular.io/guide/displaying-data) 페이지의 [Showing an array property with *ngFor](https://angular.io/guide/displaying-data#ngFor) 부분과 [Template Syntax](https://angular.io/guide/template-syntax) 페이지의 [ngFor](https://angular.io/guide/template-syntax#ngFor) 부분을 자세히 읽어보십시오.

`<li>` 태그 내에, 히어로 템플릿 변수를 사용하여 히어로의 프로퍼티를 표시하는 컨텐츠를 추가합니다.
```
app.component.ts (ngFor template)
```
```html
<li *ngFor="let hero of heroes">
  <span class="badge">{{hero.id}}</span> {{hero.name}}
</li>
```
브라우저를 새로고침하면, 히어로 목록이 나타납니다.

### 히어로 style

사용자는 마우스 오버된 히어로와 선택된 히어로를 시각적으로 확인할 수 있어야 합니다. 

컴포넌트에 style을 추가하려면 `@Component` 어노테이션의 `styles` 프로퍼티를 다음과 같이 CSS 클래스 선택자들로 설정합니다.

```
src/app/app.component.ts (styles)
```
```javascript
styles: [`
  .selected {
    background-color: #CFD8DC !important;
    color: white;
  }
  .heroes {
    margin: 0 0 2em 0;
    list-style-type: none;
    padding: 0;
    width: 15em;
  }
  .heroes li {
    cursor: pointer;
    position: relative;
    left: 0;
    background-color: #EEE;
    margin: .5em;
    padding: .3em 0;
    height: 1.6em;
    border-radius: 4px;
  }
  .heroes li.selected:hover {
    background-color: #BBD8DC !important;
    color: white;
  }
  .heroes li:hover {
    color: #607D8B;
    background-color: #DDD;
    left: .1em;
  }
  .heroes .text {
    position: relative;
    top: -3px;
  }
  .heroes .badge {
    display: inline-block;
    font-size: small;
    color: white;
    padding: 0.8em 0.7em 0 0.7em;
    background-color: #607D8B;
    line-height: 1em;
    position: relative;
    left: -1px;
    top: -4px;
    height: 1.8em;
    margin-right: .8em;
    border-radius: 4px 0 0 4px;
  }
`]
```
다중 행 문자열을 위해 역 따옴표 표기법 사용을 잊지마십시오.

이 styles을 추가하면 파일을 훨씬 오래 사용할 수 있습니다. 이후 튜토리얼에서, style를 별도의 파일로 옮깁니다.

컴포넌트에 styles를 지정하면, 그 styles는 해당 컴포넌트로 범위가 지정됩니다. 이 styles는 오직 `AppComponent`에만 적용되고, 외부 HTML에 영향을 미치지 않습니다.

히어로를 표시하기 위한 템플릿은 다음과 같습니다.
```
src/app/app.component.ts (styled heroes)
```
```html
<h2>My Heroes</h2>
<ul class="heroes">
  <li *ngFor="let hero of heroes">
    <span class="badge">{{hero.id}}</span> {{hero.name}}
  </li>
</ul>
```

### 히어로 선택

이제 앱은 히어로 목록 뿐만 아니라, 단일 히어로의 세부 정보를 표시합니다. 그러나 목록과 세부 정보는 연결되어 있지 않습니다. 사용자가 목록에서 히어로를 선택할 때, 선택한 히어로가 세부 정보에 나타나야 합니다. 이 UI 패턴을 "master/detail" 이라고 합니다. 이 경우에는, *master*는 히어로 목록이고, *detail*은 선택된 히어로 입니다.

다음으로 클릭 이벤트에 바인드된 `selectedHero` 프로퍼티를 통해 master와 detail을 연결할 것입니다.

#### 클릭 이벤트 핸들링

다음과 같이 `<li>`에 클릭 이벤트를 바인딩합니다.
```
app.component.ts (template excerpt)
```
```html
<li *ngFor="let hero of heroes" (click)="onSelect(hero)">
  ...
</li>
``` 
괄호는 `<li>` 엘리먼트의 `click` 이벤트를 대상으로 식별합니다. `onSelect(hero)` 표현식은 `AppComponent`의 `onSelect()` 메서드를 호출하여 템플릿 입력 변수 `hero`를 인자로 전달합니다. 이 인자는 이전에 `ngFor` 지시자에서 정의한 `hero` 변수와 같습니다. (`let hero` 부분)
> [User input](https://angular.io/guide/user-input)페이지와 [Template Syntax](https://angular.io/guide/template-syntax)페이지의 [Event binding](https://angular.io/guide/template-syntax#event-binding)부분을 자세히 알아보십시오.

#### 선택한 히어로를 나타내는 클릭 이벤트 handler 추가

히어로의 목록을 보여주고 있고 하나의 히어로를 표시하지 않으므로, 더이상 `hero` 프로퍼티가 필요하지 않습니다. 그러나 사용자는 히어로 중 하나를 클릭하여 선택할 수 있습니다. 그래서 다음과 같이 `hero`프로퍼티를 간단한 `selectedHero`로 대체합니다.
```
src/app/app.component.ts (selectedHero)
```
```javascript
selectedHero: Hero;
```

사용자가 히어로를 선택하기 전에는 모든 히어로 이름은 선택되지 않은 상태여야 하므로, `hero`와 마찬가지로 `selectedHero`를 초기화 하지 않습니다.

`selectedHero`프로퍼티에 사용자가 클릭한 `hero`를 설정하는 `onSelect()` 메소드를 추가합니다.
```
src/app/app.component.ts (onSelect)
```
```javascript
onSelect(hero: Hero): void {
  this.selectedHero = hero;
}
```

템플릿은 여전히 이전 `hero` 프로퍼티를 참조하고 있습니다. 다음과 같이 새 `selectedHero` 프로퍼티에 바인딩 하십시오.
```
app.component.ts (template excerpt)
```
```html
<h2>{{selectedHero.name}} details!</h2>
<div><label>id: </label>{{selectedHero.id}}</div>
<div>
    <label>name: </label>
    <input [(ngModel)]="selectedHero.name" placeholder="name"/>
</div>
```

#### ngif로 빈 상세 정보 감추기

앱 초기 로드 시, `selectedHero`는 정의되지 않았습니다. 사용자가 히어로의 이름을 클릭할 때, 선택된 히어로의 값이 초기화됩니다. Angular는 정의되지 않은 `selectedHero`를 표시할 수 없으며 브라우저 콘솔을 살펴보면 다음과 같은 에러를 확인할 수 있습니다.
```
EXCEPTION: TypeError: Cannot read property 'name' of undefined in [null]
```

`selectedHero.name`가 템플릿에 표시되더라도, 히어로가 선택될 때까지 상세 정보를 DOM 밖으로 유지해야 합니다.

`<div>`를 추가하여 템플릿의 히어로 상세 정보 HTML를 하위 엘리먼트로 수정합니다. 그다음에 `ngIf` 내장 지시자를 추가하고 컴포넌트의 `selectedHero` 프로퍼티를 설정합니다.

```
src/app/app.component.ts (ngIf)
```
```html
<div *ngIf="selectedHero">
  <h2>{{selectedHero.name}} details!</h2>
  <div><label>id: </label>{{selectedHero.id}}</div>
  <div>
    <label>name: </label>
    <input [(ngModel)]="selectedHero.name" placeholder="name"/>
  </div>
</div>
```

> `ngIf`의 앞부분에 (`*`) 특수문자를 잊지마세요.

앱은 더이상 실패하지 않고 다시 브라우저에 이름 목록을 표시합니다.

선택된 히어로가 없을 때, `ngIf` 지시자는 DOM에서 히어로 상세 정보 HTML을 삭제합니다.

사용자가 히어로를 선택할 때 `selectedHero`가 정의되며, `ngIf`는 히어로 세부 정보 HTML을 DOM에 추가하고 nested 바인딩을 확인합니다.

> `ngIf` 및 `ngFor`에 대한 자세한 내용은 [Structural Directives](https://angular.io/guide/structural-directives) 페이지와 [Template Syntax](https://angular.io/guide/template-syntax) 페이지의 [Built-in directives](https://angular.io/guide/template-syntax#directives) 부분을 참고하십시오.

#### 선택된 히어로의 styles

선택된 히어로의 상세 정보가 히어로 목록 아래에 나타나지만, 선택한 히어로를 목록 자체에서 식별하는 것은 어렵습니다.

위에서 추가한 `styles` 메타데이터에는 `selected`라는 커스텀 CSS 선택자 클래스가 있습니다. 선택된 히어로를 더 잘 식별할 수 있게 하기 위해서 사용자가 히어로 이름을 클릭할 때 이 `selected` 클래스를 `<li>`에 적용할 것입니다. 예를 들어, 사용자가 "Magneta"를 클릭하면 다음과 같이 기존과 다르지만 비슷한 배경 색상으로 렌더 되야 합니다.<br/><br/>
![](https://angular.io/generated/images/guide/toh/heroes-list-selected.png)
<br/><br/>
템플릿에서 아래와 같이 `<li>`에 `[class.selected]`를 바인딩 하십시오.
```
app.component.ts (setting the CSS class)
```
```javascript
[class.selected]="hero === selectedHero"
```
(`hero === selectedHero`) 표현식이 `true`일 때, Angular는 `selected` 클래스를 추가합니다. 표현식이 `false` 일때는 `selected` 클래스를 삭제합니다.
> [`class`] 바인딩에 대한 더 자세한 내용은 [Template Syntax](https://angular.io/guide/template-syntax#ngClass) 가이드를 참고하십시오.

`<li>` 의 마지막 버전은 아래와 같습니다.

```
app.component.ts (styling each hero)
```
```html
<li *ngFor="let hero of heroes"
  [class.selected]="hero === selectedHero"
  (click)="onSelect(hero)">
  <span class="badge">{{hero.id}}</span> {{hero.name}}
</li>
```
"Magneta"를 클릭한 후에, 다음과 같아 보일 것입니다.
<br/><br/>
![](https://angular.io/generated/images/guide/toh/heroes-list-1.png)
<br/>

다음은 현재 `app.component.ts` 입니다.
```
src/app/app.component.ts
```
```javascript
import { Component } from '@angular/core';

export class Hero {
  id: number;
  name: string;
}

const HEROES: Hero[] = [
  { id: 11, name: 'Mr. Nice' },
  { id: 12, name: 'Narco' },
  { id: 13, name: 'Bombasto' },
  { id: 14, name: 'Celeritas' },
  { id: 15, name: 'Magneta' },
  { id: 16, name: 'RubberMan' },
  { id: 17, name: 'Dynama' },
  { id: 18, name: 'Dr IQ' },
  { id: 19, name: 'Magma' },
  { id: 20, name: 'Tornado' }
];

@Component({
  selector: 'my-app',
  template: `
    <h1>{{title}}</h1>
    <h2>My Heroes</h2>
    <ul class="heroes">
      <li *ngFor="let hero of heroes"
        [class.selected]="hero === selectedHero"
        (click)="onSelect(hero)">
        <span class="badge">{{hero.id}}</span> {{hero.name}}
      </li>
    </ul>
    <div *ngIf="selectedHero">
      <h2>{{selectedHero.name}} details!</h2>
      <div><label>id: </label>{{selectedHero.id}}</div>
      <div>
        <label>name: </label>
        <input [(ngModel)]="selectedHero.name" placeholder="name"/>
      </div>
    </div>
  `,
  styles: [`
    .selected {
      background-color: #CFD8DC !important;
      color: white;
    }
    .heroes {
      margin: 0 0 2em 0;
      list-style-type: none;
      padding: 0;
      width: 15em;
    }
    .heroes li {
      cursor: pointer;
      position: relative;
      left: 0;
      background-color: #EEE;
      margin: .5em;
      padding: .3em 0;
      height: 1.6em;
      border-radius: 4px;
    }
    .heroes li.selected:hover {
      background-color: #BBD8DC !important;
      color: white;
    }
    .heroes li:hover {
      color: #607D8B;
      background-color: #DDD;
      left: .1em;
    }
    .heroes .text {
      position: relative;
      top: -3px;
    }
    .heroes .badge {
      display: inline-block;
      font-size: small;
      color: white;
      padding: 0.8em 0.7em 0 0.7em;
      background-color: #607D8B;
      line-height: 1em;
      position: relative;
      left: -1px;
      top: -4px;
      height: 1.8em;
      margin-right: .8em;
      border-radius: 4px 0 0 4px;
    }
  `]
})
export class AppComponent {
  title = 'Tour of Heroes';
  heroes = HEROES;
  selectedHero: Hero;

  onSelect(hero: Hero): void {
    this.selectedHero = hero;
  }
}
```

## 요약

- The Tour of Heroes 앱은 선택 가능한 히어로 목록을 표시합니다.
- 히어로를 선택 및 히어로 상세 정보 보기 기능을 추가하였습니다.
- 컴포넌트 템플릿에 `ngIf`와 `ngFor` 내장 지시자를 사용하는 법을 배웠습니다.

앱은 [live example](https://angular.io/generated/live-examples/toh-pt2/eplnkr.html)/[download example](https://angular.io/generated/zips/toh-pt2/toh-pt2.zip)과 같이 보일 것입니다.

## 다음 장에서는?

The Tour of Heroes을 확장했지만 아직 완성한 것은 아닙니다. 그리고 앱은 하나의 컴포넌트 덩어리가 되어서는 안됩니다. [다음 페이지](https://github.com/seongdohee/TIL/wiki/angular.io-::-Multiple-Components)에서는 앱을 하위 컴포넌트들로 분할하여 사용할 것입니다.
