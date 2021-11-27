Description
---
* UI에 메모 편집기를 띄우는 것을 관리하는 파일이다. 화면에 편집기를 띄울지 말지, 또 편집되는 메모의 id가 무엇인지 등을 관리한다.

observable: {editor, newEditor, id}
---

* editor: 기존 메모를 수정하기 위한 편집기를 UI에 띄울지 말지를 결정하는 state (true면 화면에 UI를 띄우게 됨).
* newEditor: 새롭게 메모를 추가하려고 할 때 편집기를 UI에 띄울지 말지를 결정하는 state.
* id: 메모를 수정하거나 새롭게 추가할 때 메모의 id를 나타내는 state. 

action: {setEditorTrue, setEditorFalse, setNewEditorTrue, setNewEditorFalse, setId}
---

* setEditorTrue: editor state를 true로 설정함.
* setEditorFalse: editor state를 false로 설정함.
* setNewEditorTrue: newEditor state를 true로 설정함
* setNewEditorFalse: newEditor state를 false로 설정함
* setId: 입력받은 id를 id state에 넣어줌.

