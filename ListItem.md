ListItem Component
=====

- 목록형 디스플레이에서 하나의 메모에 해당하는 컴포넌트
- 아이콘, 메모 제목, 메모 내용의 요약을 표시한다
  * TODO 디자인에 맞춰서 업데이트
- `List` 컴포넌트에서 활용

ListItemContainer
-----

props: `title`, `content`, `uid`, `time`, `showCheckbox`, `checkedItemHandler`, `setTrue`, `setId`

- title과 content를 그대로 ListItemPresenter에 전달.
- TODO: title, content뿐만이 아닌 앞으로 확장될 메모 오브젝트를 전달하기 위해 리팩토링 필요.

- 사용자가 메모를 클릭하면 Editor화면이 떠서 수정할 수 있도록 onClick = {() => setId(uid)} event를 추가했다. 사용자가 메모를 클릭하면 setId 함수에 의해 클릭한 메모의 id가 MainApp 컴포넌트에 업데이트 된다. 따라서 id를 통해 사용자가 editor에서 수정한 메모가 무엇인지 특정지을 수 있으며, 수정한 정보를 local storage에 다시 저장한다.
- title, content, setTime, showCheckbox, bchecked, checkHandler, setTrue를 ListItemPresenter에 전달함.
- setTime은 메모가 마지막으로 수정된 날짜 + 시간을 리턴하는 함수이다. 화면에 display할 때 사용자가 알아보기 쉽도록 raw time data를 수정해준다.
- showCheckbox는 checkbox를 보여줄지 말지를 담고있는 boolean state이다.
- bchecked는 현재 checkbox가 check되어있는지 아닌지를 담고있는 boolean state이다.
- checkHandler는 checkbox가 check되어 있으면 bchecked를 true로 설정하고, check되어 있지 않으면 bchecked를 false로 설정하는 react hook에 의해 생성된 함수이다.
- setTrue는 editor를 보여줄지 말지를 담고있는 boolean state이다.


ListItemPresenter
-----

props: `title`, `content`, `time`, `showCheckbox`, `bchecked`, `setTrue`

- `<div>`로 목록형 아이템을 실제로 표현.
- TODO: Container와 마찬가지로 앞으로 확장될 메모 오브젝트를 표현하기 위해 리팩토링 필요.
- `const style` : 목록형 아이템 하나의 size, margin 등을 정의함.
  * css를 다른 파일에 한번에 모아서 표현할 수 있으면 좋을 것 같다.

- 메모의 title, content, 마지막으로 수정된 시간을 리턴해서 화면에 display하는 역할을 함.
- 사용자가 delete 버튼을 눌러서 showCheckbox state가 true가 되면 화면에 checkbox를 띄운다.
- 사용자가 메모를 click하면 editor를 띄워서 수정할 수 있도록 함.