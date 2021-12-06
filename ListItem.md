ListItem Component
=====

- 목록형 디스플레이에서 하나의 메모에 해당하는 컴포넌트
- 아이콘, 메모 제목, 메모 내용의 요약을 표시한다
- `ListIt` 컴포넌트에서 활용

index
-----

- props: `storeEditor`, `storeData`, `title`, `content`, `uid`, `time`, `showCheckbox`, `checkedItemHandler`


- 사용자가 메모를 클릭하면 Editor화면이 떠서 수정할 수 있도록 onClick={() => {controlEditor.setId(uid); dataManage.setExistingMemoObj(dataManage.cwd, uid)}} event를 발생시킴. 사용자가 메모를 클릭하면 setId 함수에 의해 클릭한 메모의 id가 MainApp 컴포넌트에 업데이트 됨. 따라서 id를 통해 사용자가 editor에서 수정한 메모가 무엇인지 특정지을 수 있으며, setExistingMemoObj를 통해 수정한 정보를 local storage에 다시 저장함.

- title, content, setTime, showCheckbox, bchecked, checkHandler, 를 ListItemPresenter에 전달함.

- setTime은 메모가 마지막으로 수정된 날짜 + 시간을 리턴하는 함수. 화면에 display할 때 사용자가 알아보기 쉽도록 raw time data를 수정해줌.

- showCheckbox는 checkbox를 보여줄지 말지를 담고있는 boolean state.

- bchecked는 현재 checkbox가 check되어있는지 아닌지를 담고있는 boolean state.

- checkHandler는 checkbox가 check되어 있으면 bchecked를 true로 설정하고, check되어 있지 않으면 bchecked를 false로 설정하는 react hook에 의해 생성된 함수.



ListItemPresenter
-----

- props: `title`, `time`, `showCheckbox`, `bchecked`, `setTrue`


- 메모의 title, content, 마지막으로 수정된 시간을 리턴해서 화면에 display하는 역할을 함.
- 사용자가 delete 버튼을 눌러서 showCheckbox state가 true가 되면 화면에 checkbox를 띄운다.
- 사용자가 메모를 click하면 editor를 띄워서 수정할 수 있도록 함.