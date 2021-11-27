Description
---
* localstorage에 저장되어 있는 memo, directory를 관리하는 파일이다. 화면에 띄워야할 메모, 디렉토리의 상태를 관리한다. 

observable: cwd, order, memoList, dirList, dataList
---

* cwd: fsPointer 오브젝트이다. 
* newEditor: 새롭게 메모를 추가하려고 할 때 편집기를 UI에 띄울지 말지를 결정하는 state.
* id: 메모를 수정하거나 새롭게 추가할 때 메모의 id를 나타내는 state. 

action: 
---

* setEditorTrue: editor state를 true로 설정함.
* setEditorFalse: editor state를 false로 설정함.
* setNewEditorTrue: newEditor state를 true로 설정함
* setNewEditorFalse: newEditor state를 false로 설정함
* setId: 입력받은 id를 id state에 넣어줌.

