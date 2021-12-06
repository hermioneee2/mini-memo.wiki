Introduction
---
* `localstorage`에 저장되어 있는 memo, directory를 관리하는 파일이다. 화면에 띄워야할 메모, 디렉토리의 상태를 관리한다. 

Observable
---

* `cwd`: 파일 시스템 오브젝트임. memo-localstorage의 함수들을 통해 지속적으로 관리됨.
* `order`: memo, directory를 정렬할 방법을 나타냄.
* `memoList`: 현재 존재하는 memo들의 List로 order에 맞게 정렬되도록 관리함.
* `dirList`: 현재 존재하는 directory들의 List로 order에 맞게 정렬되도록 관리함.
* `dataList`: memoList, dirList를 합쳐놓은 총 data들의 List임.
* `theme`: light/dark theme을 설정하는 변수.
* `themeString`: light/dark theme의 string.

Action: 
---

* `relaodCwd`: `localstorage`로부터 새로운 fs 오브젝트를 load함.
* `setCwd`: 입력받은 cwd로 새롭게 기존 cwd를 새롭게 set함.
* `setChangeDir`: cwd를 `memo-localstorage`의 `changeDir` 함수로 새롭게 set함.
* `setParentDir`: cwd를 `memo-localstorage`의 `parentDir` 함수로 새롭게 set함.
* `setOrder`: 입력받은 order로 기존 order를 새롭게 set함.
* `setMemoList`: 현재 order에 맞춰서 `memoList`를 정렬함.
* `setDirList`: 현재 order에 맞춰서 `dirList`를 정렬함.
* `setDataList`: 현재 order에 맞춰서 정렬된 `memoList`, `dirList`를 합쳐서 `dataList`에 입력함.
* `setLightTheme`: 전체 스타일을 light theme으로 변경함.
* `setDarkTheme`: 전체 스타일을 Dark theme으로 변경함.

