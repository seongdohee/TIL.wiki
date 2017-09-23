# Tutorial: Tour of Heroes

이 가이드의 가장 큰 계획은 인력 관리 기관이 히어로의 안정을 관리하는 데 도움을 되는 앱을 제작하는 것입니다.

Tour of Heroes 앱은 Angular 핵심 기본 사항을 다룹니다. 히어로 리스트를 수집 및 표시, 세부사항 편집, 탐색 등 본격적으로 데이터 기반 앱에서 기대할 수 있는 많은 기능을 갖춘 기본 앱을 구축하게 됩니다.  

기본으로 제공하는 directive를 사용하여 요소를 보여주거나 숨기고, 히어로 데이터 목록을 표시합니다. 히어로의 세부 정보와 히어로의 배열을 보여주는 컴포넌트를 만듭니다. 읽기 전용 데이터에 단방향 데이터 바인딩을 사용합니다. 수정 가능한 필드를 추가하여 양방향 데이터 바인딩으로 모델을 업데이트합니다. 키보드 입력이나 마우스 크릵과 같은 사용자 이벤트를 컴포넌트에 바인딩합니다.

## 무엇을 만들까요?

다음은 가장 히어로다운 히어로를 보여주는 대시보드가 시작 화면인 이 튜토리얼의 아이디어 도표입니다.

![](https://angular.io/generated/images/guide/toh/heroes-dashboard-1.png)

대시보드 화면 위의 두 링크(Dashboard, Heroes 버튼)를 클릭하여 대시보드와 히어로를 탐색할 수 있습니다.

대시보드의 "Magneta" 히어로를 클릭하면, 라우터가 이 히어로의 이름을 변경할 수 있는 "Hero Details" 화면으로 이동합니다.  

![](https://angular.io/generated/images/guide/toh/hero-details-1.png)

뒤로가기 버튼을 클릭하면 다시 대시보드 화면으로 돌아갑니다. 상단의 링크는 메인 화면들 중 하나로 안내합니다. "Heroes"를 클릭하면 화면에 히어로 마스터 목록이 표시됩니다.

![](https://angular.io/generated/images/guide/toh/heroes-list-2.png)

다른 히어로 이름을 클릭하면, 목록 하단의 읽기 전용 세부 부분에 선택한 히어로의 정보를 반영합니다.  
![](https://angular.io/generated/images/guide/toh/nav-diagram.png)  

이 앱이 작동중인 모습은 다음과 같습니다.  
![](https://angular.io/generated/images/guide/toh/toh-anim.gif)

## 다음 장에서는?

히어로 앱을 단계별로 제작합니다. 각 단계는 ..

이 튜토리얼을 따라 Angular의 핵심 기본 사항에 익숙해집니다.

이제 간단한 [hero editor](https://github.com/seongdohee/TIL/wiki/angular.io-::-The-Hero-Editor)구축을 시작하십시오.