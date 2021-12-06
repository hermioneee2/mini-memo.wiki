Introduction
=====

- 포스트잇형 디스플레이에서 하나의 메모에 해당하는 컴포넌트
- 메모 제목, 메모 내용을 표시한다
- `PostIt` 컴포넌트에서 활용


index
-----

- props: `storeEditor`, `storeData`, `title`, `content`, `uid`, `time`, `showCheckbox`, `checkedItemHandler`

- 사용자가 메모를 클릭하면 Editor화면이 떠서 수정할 수 있도록 `onClick={() => {controlEditor.setId(uid); dataManage.setExistingMemoObj(dataManage.cwd, uid)}}` event를 발생시킴. 사용자가 메모를 클릭하면 `setId` 함수에 의해 클릭한 메모의 id가 `MainApp` 컴포넌트에 업데이트 됨. 따라서 id를 통해 사용자가 editor에서 수정한 메모가 무엇인지 특정지을 수 있으며, `setExistingMemoObj`를 통해 수정한 정보를 local storage에 다시 저장함.
- `title`, `content`, `showCheckbox`, `bchecked`, `checkHandler`를 `PostItItemPresenter`에 전달함.
- `showCheckbox`는 checkbox를 보여줄지 말지를 담고있는 boolean state.
- `bchecked`는 현재 checkbox가 check되어있는지 아닌지를 담고있는 boolean state.
- `checkHandler`는 checkbox가 check되어 있으면 bchecked를 true로 설정하고, check되어 있지 않으면 `bchecked`를 false로 설정하는 react hook에 의해 생성된 함수.



PostItItemPresenter
-----

props: `storeEditor`, `storeData`, `title`, `content`, `showCheckbox`, `bchecked`, `checkHandler`

- 메모의 `title`, `content`을 리턴해서 화면에 display하는 역할을 함.
- 사용자가 delete 버튼을 눌러서 `showCheckbox` state가 true가 되면 화면에 checkbox를 띄움.
- 사용자가 메모를 click하면 editor를 띄워서 수정할 수 있도록 함.

## bChecked
* 각 메모별로 `bChecked`라는 flag를 가지고, 이 플래그로 checkbox의 checking 여부를 결정.
* 이 체크박스가 변경되었을때의 이벤트는, `onChange`일때 `checkHandler`를 불러서 플래그를 on/off하고, 또 `MainApp`에서 넘겨받은 `checkedItemHandler`로 해당하는 `uid`와 플래그를 인자로 사용하여 함수를 부름. (이 함수가 불리면 플래그에 따라 `delItems`의 리스트가 변경됨.) 