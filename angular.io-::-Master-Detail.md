# Master Detail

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
다음 명령어를 실행하십시오.
```
npm start
```
