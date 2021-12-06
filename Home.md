Welcome to the mini-memo wiki!
====

--------------------

Components
----

### _메모 앱을 주로 구성하는 React Component 각각에 대한 설명_

* [[App]]
* [[MainApp(Header)]]
* [[List]]
* [[ListDirItem]]
* [[ListItem]]
* [[PostIt]]
* [[PostItDirItem]]
* [[PostItItem]]
* [[AddMemo]]
* [[Editor]]
* [[BreadCrumb]]
* [[Theme]]


메모 데이터 관리
---

### _메모 데이터를 persistent하게 보관하기 위해 localStorage API를 활용_

* [[메모 저장 및 관리 - 개요|Memo-Storage]]
* [[앱 컴포넌트에서 디렉토리와 메모 상태를 관리하는 방법|component-fs-state]]
* [[High-level API for storing memo in localStorage (memo-localstorage.js)|memo-localstorage]]

localStorage API를 활용하여 가상의 파일 시스템을 구축하는 코드의 경우 라이브러리화([라이브러리 NPM 패키지 링크](https://www.npmjs.com/package/@systemop/localstorage-fs))하여 관리함.

해당 라이브러리의 API 문서는 [링크](https://github.com/yusungsim/localstorage-fs/wiki)를 참조.

---


Mobx 상태 관리
---
### _React Project 상태관리를 위해 Mobx를 활용_

* [[Mobx를 활용한 상태관리 - 개요]]

### _Mobx를 구성하는 Store들에 대한 설명_
* [[controlEditor.js]]
* [[dataManage.js]]
* [[urlStore.js]]
---


NAVER OPEN API와 서버(백엔드)
---
* [[NAVER OPEN API]]
* [[서버(백엔드)]]


References
---
* [리액트 핵심 강좌](https://velopert.com/3613)
* [Container-Presenter 패턴](https://velog.io/@dolarge/React-Container-Presenter-%ED%8C%A8%ED%84%B4)
* [styled-components 소개](https://hellominchan.tistory.com/99)
* [react-modal 소개](https://velog.io/@seungsang00/React-React-Modal)
* [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
* [Quill editor](https://quilljs.com/)