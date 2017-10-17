# Multiple Components

`AppComponent`는 지금 모든 것들을 하고 있습니다. 처음에는 하나의 히어로를 보여주었습니다. 그 다음 히어로 목록과 히어로 상세 정보가 모두 포함된 master/detail 양식이 되었습니다. 곧 새로운 요구사항과 기능이 추가될 것입니다. 하나의 컴포넌트 위에 계속 기능을 추가할 수는 없으며, 이는 유지 관리를 불가능하게 합니다.

특정 task나 workflow에 각각 중점을 두고 하위 컴포넌트로 분리해야 합니다. 결국 `AppComponent`는 분리된 하위 컴포넌트를 호스팅하는 단순한 껍데기가 될 수 있습니다.

이 페이지에서는 첫번째 단계로 히어로 상세 정보를 별도의 재사용 가능한 컴포넌트로 분리합니다. 이 페이지를 완료했을 때, 앱은 [live example](https://angular.io/generated/live-examples/toh-pt3/eplnkr.html)/[download example](https://angular.io/generated/zips/toh-pt3/toh-pt3.zip)과 같이 보일 것입니다.

## 시작하기 전에

이 페이지를 시작하기 전에, Tour of Heroes의 구조가 다음 구조가 일치하는지 확인하십시오. 일치하지 않는다면, 이전 페이지로 돌아가십시오.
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
이전 처럼 터미널 창에 `npm start` 명령을 실행하여 Tour of Heroes를 빌드하는 동안 앱을 계속 컴파일하고 실행 상태로 유지합니다.

## 히어로 상세 정보 컴포넌트 만들기

`app/` 폴더에 `hero-detail.component.ts`라는 이름의 파일을 추가합니다. 이 파일에는 새 `HeroDetailComponent`가 저장됩니다.

파일 및 컴포넌트는 Angular [style 가이드](https://angular.io/guide/styleguide#naming)에 서술된 표준을 따릅니다.

- 컴포넌트 클래스명은 파스칼 표기법으로 명명되어야 하며, "Component"라는 단어로 끝나야합니다. 히어로 상세 정보 컴포넌트는 `HeroDetailComponent` 입니다.
- 컴포넌트 파일명은 각 단어 사이를 `-`로 구분하는 [*lower dash case*](https://angular.io/guide/glossary#dash-case)를 사용하고, `.component.ts`로 끝나야 합니다. `HeroDetailComponent` 클래스는 
`hero-detail.component.ts` 파일에 있습니다.

다음과 같이 `HeroDetailComponent `를 작성합니다.
```
app/hero-detail.component.ts (initial version)
```
```javascript
import { Component } from '@angular/core';

@Component({
  selector: 'hero-detail',
})
export class HeroDetailComponent {
}
```

컴포넌트를 정의하려면, 항상 `Component` 심볼을 import 해야합니다.

`@Component` 데코레이터는 컴포넌트를 위한 Angular 메타데이터를 제공합니다. `hero-detail` CSS 선택자는 상위 컴포넌트 템플릿 내부의 컴포넌트를 식별하는 엘리먼트 태그와 일치합니다. 이 튜토리얼 마지막 부분에서, `<hero-detail>` 엘리먼트를 `AppComponent` 템플릿에 추가할 것입니다.

컴포넌트 클래스는 항상 다른 위치에서 `import` 하기 때문에, 마찬가지로 해당 컴포넌트 클래스를 `export` 하십시오.

### 히어로 상세 템플릿

히어로 상세 보기 기능을 `HeroDetailComponent`로 이동하려면, `AppComponent` 템플릿의 최하단에서 히어로 상세 내용을 잘라내기하여 `@Component` 메타데이터의 새 템플릿 프로퍼티로 붙여넣으십시오.

`HeroDetailComponent`는 선택되지 않은 히어로를 가지고 있습니다. 모든 템플릿에서 "selectedHero"를 "hero"로 수정합니다. 작업을 완료하면, 새 템플릿은 아래와 같을 것입니다.

```
src/app/hero-detail.component.ts (template)
```
```javascript
@Component({
  selector: 'hero-detail',
  template: `
    <div *ngIf="hero">
      <h2>{{hero.name}} details!</h2>
      <div><label>id: </label>{{hero.id}}</div>
      <div>
        <label>name: </label>
        <input [(ngModel)]="hero.name" placeholder="name"/>
      </div>
    </div>
  `
})
```

### *hero* 프로퍼티 추가

`HeroDetailComponent` 템플릿은 컴포넌트의 `hero` 프로퍼티를 바인딩됩니다. 다음과 같이 `HeroDetailComponent`에 프로퍼티를 추가합니다.
```
src/app/hero-detail.component.ts (hero property)
```
```javascript
hero: Hero;
```
`hero` 프로퍼티는 `Hero`의 인스턴스 타입으로 지정되었습니다. `Hero` 클래스는 여전히 `app.component.ts` 파일에 있습니다. 이제 `Hero` 클래스의 참조를 필요로 하는 두 컴포넌트가 있습니다. Angular [style 가이드](https://angular.io/guide/styleguide)는 파일 당 하나의 클래스를 권장합니다.

`Hero` 클래스를 `app.component.ts`에서 자신의 `hero.ts` 파일로 이동합니다.

```
src/app/hero.ts
```
```javascript
export class Hero {
  id: number;
  name: string;
}
```

이제 `Hero` 클래스는 자신의 파일에 있으며, `AppComponent`와 `HeroDetailComponent`가 import 하고 있습니다. 
`app.component.ts` 파일과 `hero-detail.component.ts` 파일의 맨 위에 다음 `import` 문을 추가하십시오.

```
src/app/hero-detail.component.ts
```
```javascript
import { Hero } from './hero';
```

### *hero* 프로퍼티를 *input* 프로퍼티로 설정