AddMemo component
=====
- props: `storeEditor`, `storeData`

- 새로운 메모를 만드는 역할을 하는 component
- 화면 우측 하단에 plus button을 고정시켜 구현했음.
- 버튼을 누르면 `controlEditor.setNewEditorTrue`와 `dataManage.setNewMemoObj`가 실행되어 새로운 `memoObj`가 생성되고 editor가 새로 pop-up 됨.
