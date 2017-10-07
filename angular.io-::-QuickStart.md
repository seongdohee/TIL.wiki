좋은 도구를 사용하면 모든 것을 직접 개발하는 것보다 어플리케이션을 쉽고 빠르게 개발할 수 있습니다.

[Angular Cli](https://cli.angular.io/)는 프로젝트를 만들고, 파일을 추가할 수 있으며, 테스트, 번들링 및 배포와 같은 다양한 개발 task를 수행할 수 있는 **command line** 도구 입니다.

이 가이드의 목표는 Angular 프로젝트의 기본 권장 사항([Style Guide](https://angular.io/guide/styleguide))을 준수하면서 [Angular Cli](https://cli.angular.io/)를 사용하여 `TypeScript`로 간단한 Angular 어플리케이션을 작성하고 실행하는 것입니다.

이 장의 끝 부분에서는 [Angular Cli](https://cli.angular.io/)를 사용한 개발의 기본 지식과 실제 어플리케이션 개발을 위한 이 가이드의 예제를 습득할 것입니다.

[다운로드](https://angular.io/generated/zips/cli-quickstart/cli-quickstart.zip) 링크를 통해 해당 예제를 다운로드 할 수도 있습니다.

## Step 1. 개발 환경 설정

개발 전에, 먼저 개발 환경 설정이 필요합니다.  

[Node.js 및 npm](https://nodejs.org/en/download/)이 설치 되어 있지 않은 경우, 설치를 진행하십시오.
> 터미널, 혹은 콘솔창에서 `node -v` 및 `npm -v`를 실행하여 node 버전이 `6.9.x`, npm 버전이 `3.x.x` 이상인지 확인합니다. 이전 버전에서는 오류가 발생하지만, 최신버전에서는 문제 없이 동작합니다.

global 영역에 [Angular Cli](https://cli.angular.io/)를 설치합니다.
```
npm install -g @angular/cli
```

## Step 2. 새 프로젝트 생성

터미널, 혹은 콘솔창을 실행합니다.

다음 명령어를 실행하여 새 프로젝트 및 뼈대가 되는 어플리케이션을 생성합니다.

```
ng new my-app
```

> 인내심을 가지세요. 새 프로젝트를 설정하는 시간의 대부분은 npm 패키지를 설치하는 데 소요됩니다.

## Step 3. 어플리케이션 실행

프로젝트 디렉토리로 이동하여 서버를 실행하십시오.
```
cd my-app
ng serve --open
```
`ng serve` 명령은 서버를 실행하고, 파일들을 감시하여 해당 파일이 변경되면 어플리케이션을 재구성합니다.  
`--open`(또는 `-o`) 옵션을 사용하면 브라우저가 자동으로 `http://localhost:4200`을 실행합니다.  

실행된 앱에서 아래와 같은 메세지를 확인할 수 있습니다.  

![](https://angular.io/generated/images/guide/cli-quickstart/app-works.png)

## Step 4. 첫번째 Angular component 편집

CLI는 첫번째 Angaulr component를 만들었습니다. 이것은 root component로, `app-root` 라고 합니다. `./src/app/app.component.ts`에서 찾을 수 있습니다.

`app-root` component 파일을 열고 `title` property를 *Welcom to app!* 에서 *Welcome to My first Angular App!!* 으로 수정합니다.

``` javascript
/* src/app/app.component.ts */

export class AppComponent {
  title = 'My First Angular App';
}
```

브라우저는 자동으로 변경한 title을 리로드 합니다. 멋져보이지만, 더 보기 좋게 바꿀 수 있습니다.  

`src/app/app.component.css`파일을 열고 아래와 같이 style을 적용합니다.

```css
/* src/app/app.component.css */

h1 {
  color: #369;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 250%;
}
```
![](https://angular.io/generated/images/guide/cli-quickstart/my-first-app.png)

## 다음 단계는 무엇입니까?

"Hello World" 앱에서 기대할 수 있는 모든것을 다룹니다.

[Tour of Heroes 튜토리얼](https://github.com/seongdohee/TIL/wiki/angular.io-::-Tutorial)과 Angular로 구축할 수 있는 앱을 제작할 준비가 되었습니다.

아니면 새로운 프로젝트 파일에 대해 더 알기 위해 조금 더 오래 머무를 수 있습니다.

## Project file

[Angular Cli](https://cli.angular.io/) 프로젝트는 빠른 테스트와 대규모 솔루션의 기초가 됩니다.

먼저, `README.md` 파일을 확인하십시오. CLI 명령어를 어떻게 사용해야 하는지에 대한 기본 정보를 가지고 있습니다. 
[Angular Cli](https://cli.angular.io/)가 작동하는 방식에 대해 더 알고 싶다면 [Angular CLI repository](https://github.com/angular/angular-cli)와 [Wiki](https://github.com/angular/angular-cli/wiki) 페이지를 방문하십시오.

생성 된 파일은 파일 중 일부는 생소할 수 있습니다.

### *src* 폴더

생성된 앱에는 `src`폴더가 있습니다. 컴포넌트, 템플릿, 스타일, 이미지 등 앱에 필요한 모든 리소스가 이 폴더에 있습니다. 이 폴더 외부에 위치한 모든 파일은 앱 구축을 지원하기 위한 파일입니다. 

```
src
│
├ app
│ ├ app.component.css
│ ├ app.component.html
│ ├ app.component.spec.ts
│ ├ app.component.ts
│ └ app.module.ts
│
├ assets
│ └ .gitkeep
│
├ environments
│ ├ environment.prod.ts
│ └ environment.ts
│
├ favicon.ico
├ index.html
├ main.ts
├ polyfills.ts
├ styles.css
├ test.ts
├ tsconfig.app.json
└ tsconfig.spec.json
```

|파일명| 설명 |
|----|-----|
|`app/app.component.{ts,html,css,spec.ts}`|앱 컴포넌트를 HTML 템플릿, CSS 스타일 시트 및 단위 테스트로 정의합니다. 앱이 발전함에 따라 nested 컴포넌트로 이루어진 트리의 루트 컴포넌트 입니다.|
|`app/app.module.ts`|Angular가 어떻게 앱을 조립하는지 알려주는 루트 모듈인 `AppModule`을 정의합니다. 지금은 `AppComponent`만 정의합니다. 곧 더 많은 컴포넌트들이 선언될 것입니다.|
|`assets/*`| 앱을 빌드할 때 이미지나 그 외 복사할 리소스 폴더 입니다.|
|`environments/*`|이 폴더에는 각 대상 환경에 대한 구성 변수를 내보내는 파일이 있으며, 앱에서 사용합니다. 이 파일은 앱을 빌드 할 때 즉시 바뀝니다. You might use a different API endpoint for development than you do for production or maybe different analytics tokens. 일부 mock 서비스를 사용할 수도 있습니다. 어느 방법이든, CLI는 당신을 도울것입니다.|
|`favicon.ico`|모든 사이트는 북마크바에서 눈에 띄고싶어 합니다. 아주 독특한 Angular 아이콘으로 시작하십시오.|
|`index.html`|사이트를 방문할 때 제공되는 기본 HTML 페이지입니다. 대부분의 경우, 편집할 필요가 없습니다. 앱을 빌드할 때 CLI가 자동으로 `JS`와 `CSS` 파일을 추가하므로 \<script\>, \<link\> 태그를 추가할 필요가 없습니다.|
|`main.ts`|앱의 최초 진입 지점(main entry point) 입니다. [JIT compiler](https://angular.io/guide/glossary#jit) 컴파일러로 앱을 컴파일하고 앱의 루트 모듈(`AppModule`)을 bootstrap하여 브라우저에서 실행합니다. 또한 코드를 변경하지 않고 `ng build` 또는 `ng build` 또는 `ng serve`에 명령어에 `--aot` 옵션을 전달하여 [AOT compiler](https://angular.io/guide/glossary#ahead-of-time-aot-compilation)를 사용할 수 있습니다.|
|`polyfills.ts`|브라우저마다 웹 펴준에 대한 지원 수준이 다릅니다. Polyfills는 이러한 차이를 표준화 하는데 도움이 됩니다. `core-js`와 `zone.js`로 꽤 안전하게 표준화 하였지만, 자세한 내용은 [Browser Support guide](https://angular.io/guide/browser-support)를 확인하십시오.|
|`styles.css`|전역 style이 여기에 있습니다. 대부분의 경우 유지 관리를 위해 컴포넌트에만 적용되는 style을 사용하고자 하지만, 모든 앱에 영향을 미치는 style은 이곳에 위치해야합니다. |
|`test.ts`|단위 테스트의 최초 진입 지점(main entry point) 입니다. 익숙하지 않은 사용자 정의 환경설정이 있지만, 편집할 필요는 없습니다.|
|`tsconfig.{app\|spec}.json`| Angular 앱(`tsconfig.app.json`) 및 단위 테스트(`tsconfig.spec.json`)에 대한 TypeScript 컴파일러 환경설정 입니다.|

### *root* 폴더

`src/`폴더는 프로젝트의 root 폴더에 있는 항목 중 하나입니다. 다른 파일들은 앱의 빌드, 테스트, 유지 보수, 문서화 및 배포를 돕습니다. 이 파일들은 root 폴더의 `src/` 옆에 있습니다.

```
my-app
│
├ e2e
│ ├ app.e2e-spec.ts
│ ├ app.po.ts
│ └ tsconfig.e2e.json
│
├ node_modules/...
├ src/...
├ .angular-cli.json
├ .editorconfig
├ .gitignore
├ karma.conf.js
├ package.json
├ protractor.conf.js
├ README.md
├ tsconfig.json
└ tslint.json
```

|파일명| 설명 |
|----|-----|
|`e2e/`|`e2e` 테스트들이 있습니다. `e2e` 테스트는 실제로 별개의 앱이므로, `src/` 하위에 있으면 안됩니다. 그래서 `tsconfig.e2e.json`을 가지고 있습니다.|
|`node_modules/`| `Node.js`는 이 폴더를 생성하고 `package.json`에 나열된 서드파티 모듈들을 다운받습니다.|
|`.angular-cli.json`| Angular CLI의 환경설정 입니다. 몇 가지 기본값을 설정하고 프로젝트가 빌드 될 때 포함될 파일을 구성할 수 있습니다.|
|`.editorconfig`|프로젝트를 사용하는 모든 사람이 동일한 에디터 환경을 가지기 위한 간단한 환경설정입니다. 대부분의 에디터는 `.editorconfig`을 지원합니다. 더 자세한 사항은 [http://editorconfig.org](http://editorconfig.org)을 참고하십시오.|
|`.gitignore`|자동으로 생성된 파일들이 커밋되지 않도록 확인하는 Git 환경설정 입니다.|
|`karma.conf.js`|[Karma test runner](https://karma-runner.github.io/) 단위 테스트 환경설정으로, `ng test`를 실행할 때 사용됩니다.|
|`package.json`|프로젝트가 사용하는 서드파티 패키지가 나열된 npm 환경설정입니다. 여기에 [사용자 정의 스크립트](https://docs.npmjs.com/misc/scripts)를 추가할 수도 있습니다.|
|`protractor.conf.js`|[Protractor](http://www.protractortest.org/#/)의 e2e 테스트 환경설정으로, `ng e2e` 실행 시 사용됩니다.| 
|`README.md`|CLI 명령 정보가 미리 입력된 프로젝트의 기본 설명서입니다. Make sure to enhance it with project documentation so that anyone checking out the repo can build your app!|
|`tsconfig.json`| TypeScript 컴파일러 환경설정 your IDE to pick up and give you helpful tooling|
|`tslint.json`|[Codelyzer](http://codelyzer.com/)와 함께 사용하는 [TSLint](https://palantir.github.io/tslint/)의 린팅 환경 설정으로, `ng lint`를 실행할 때 사용됩니다. 린팅은 코드 스타일을 일관되게 유지하는 것에 도움을 줍니다.|

> **다음 단계는?**  
Angular를 처음 사용하는 경우 [튜토리얼](https://github.com/seongdohee/TIL/wiki/angular.io-::-Tutorial)을 계속 진행하십시오. 이미 Angular CLI 설정을 사용하고 있다면, "Setup" 단계를 건너뛸 수 있습니다.
