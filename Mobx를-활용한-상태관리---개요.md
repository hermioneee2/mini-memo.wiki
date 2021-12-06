Mobx를 활용한 상태관리
===

Introduction
---

* Problem: 기존 상태관리는 React Hook의 `useState`, `setState`를 사용해서 했음.
  - React hook을 통해 state를 관리하다보면 component끼리 수많은 props를 전달해야 하고, 구조가 복잡해짐.
  - 또한, `state`, `setState` function이 여러 component에 분포되어 있다보니 자동으로 렌더링되는 react 특성 상 정확히 몇번 렌더링 되는지 관리하기가 힘들어짐.

* Solution: 상태관리 라이브러리 중 하나인 MobX를 사용 
  - Mobx를 사용하면 이전처럼 props로 `state`, `setState` function들을 전달할 필요가 없어짐.
  - 대표적인 상태관리 라이브러리 Redux보다 상대적으로 진입장벽이 낮아 사용함에 있어서 수월함.

* Implemetation: 
  - 새로운 Stores 디렉토리를 만들어 상태관리하려는 state들을 모아둠.
  - Editor 상태 관리를 위해서 `controlEditor.js` 파일을 생성함.
  - 그리고 memo, directory 데이터 상태관리를 위해서 `dataManage.js` 파일을 생성함.
