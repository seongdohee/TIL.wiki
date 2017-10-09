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