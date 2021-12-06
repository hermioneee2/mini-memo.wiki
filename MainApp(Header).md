# Introduction

`MainApp` 폴더 아래의 index.js 파일은 프로그램의 메인 파일로, 각각의 component들을 render하고 header에 위치한 기능들을 구현한다.

-------


## 파일 및 폴더 삭제
- `delItems`라는 셋으로 클릭으로 지워야할 아이템 리스트를 저장하고, `delMemo`함수로 `delItems`에 있는 모든 아이템을 데이터에서 삭제함. 체크리스트에서 체크될 때 해당 메모를 `delItems`에 추가하기 위해 `checkedItemHandler`를 만들었으며, 이를 `ListIt`와 `PostIt`에 handler로 넘겨줌. 인자를 `id`와 `isChecked` flag를 받아 check되었으면 item에 넣고 uncheck되면 item에서 삭제. 

- 휴지통 아이콘을 눌렀을때는 `showCheckbox` flag로 휴지통 드롭다운을 보여주고 checkbox들을 보여줌. 이 `showCheckbox`도 각각 리스트와 포스트잇에 넘겨줌으로써 checkbox의 show 여부를 결정.

## Display 전환
- display의 경우 `LIST`와 `POSTIT` 두가지 종류가 있음. 
- `handleDispIconClick` 함수로 display 변수를 바꿔주고, display변수에 따라 icon을 다르게 보여줘서 토글을 구현. 또 display 변수에 따라 `<List/>`와 `<PostIt/>`을 선택해서 보여줌.

## 폴더 생성 기능
- 폴더 생성 버튼을 누르면 `showDirInput`이 `true`로 바뀌어 input이 나타남. input에 폴더의 이름을 적고 add 버튼을 누르면 새로운 `dirData`를 생성하고 데이터 저장 library를 사용하여 localstorage에 저장함. 그 후 `dataManage` 를 활용, 새로운 화면을 render함.

## theme 변경 기능
- settings 버튼을 클릭 시 `showSettings`가 true로 바뀌어 dropdown이 나타남. light/dark theme을 클릭하면 `stores.dataManage.js`(MobX)의 값을 변경해서 새로운 CSS가 적용되게 함. 
- `StyledComponent`의 `theme provider`를 사용하여 구현하였고, 전체 component위에 theme의 값을 props로 넘겨주어 한번에 모든 CSS를 적용하게 만듦.

## OutsideAlerter
- 폴더 생성버튼, 삭제 버튼, 세팅 버튼(theme change)을 클릭 후 해당 버튼 이외의 곳을 클릭했을 때 dropdown이 닫히게 하는 함수를 구현함. 
- `eventlistener(mousedown)` 속 `useEffect`와 `useRef`를 통해 현재 클릭한 곳이 해당 기능과 관련된 곳 인지를 확인한 후 아니라면 dropdown들의 hook을 모두 `false`로 설정해서 dropdown을 닫히게 함.



# Edit History
* 2021-11-03: Header was originally designed to only include header with icons and "MiniMemo" title.
* 2021-11-08: delete 구현하면서 header에서 누르는 아이콘에서 list로 onClick event를 전달해주기 위해 header 파일에 다른 component들을 추가하는 방식으로 변경. 기존에는 header와 다른 components들이 형제관계에 있어 전달이 어려웠으나, 변경 후 관리가 쉬워짐.
* 2021-11-10: 원래 delete 버튼이 list에 있었는데 휴지통 아이콘 누르면 드롭다운으로 나오게 header에 속하도록 변경. 이는 디자인 적인 이유도 있지만 추후 postit 추가 구현시 delete버튼을 통일하기 위함도 있음.
* 2021-11-11: 함수들이 추가되고 모든 main components들이 이 파일에 추가되면서 코드가 복잡해짐. 따라서 style들은 최대한 const로 저장하거나 styled-components를 활용하여 하단에 배치.
* 2021-11-11: 원래는 checkedItemHandler가 ListItems에 있어서 delItems를 다 아래로 넘겨줘야 했는데, delItems는 header에서 모두 관리하고 handler만 넘겨줌으로써 listItems에서 check된 item에 따라 delItems리스트를 바꾸게 함. 이로써 delete후에 전체 페이지 리로딩없이 delete가 반영이 되도록 함.
* 2021-11-12: react hook 중 useState()를 통해 새롭게 id를 생성함. id는 사용자가 메모를 click했을 시, 클린된 memo의 id를 받아와서 editor에게 전달하는 역할을 한다. 그러면 editor는 메모가 수정되었을 때 local-storage에 접속하여 id를 통해 memo를 식별하고, 그 memo 내용을 변경한다.
* 2021-11-12: setShowEditorTrue는 editor가 화면상에 보이도록 하는 함수이다. 이를 <List/>에 props로 전달하여 메모를 클릭할 시 editor가 화면에 나와서 memo를 수정할 수 있도록 구성함.
* 2021-11-17:새로운 폴더를 생성하기 위한 아이콘을 추가했습니다. 삭제 기능과 비슷한 방식으로 아이콘을 클릭할 시 `Input` 컴포넌트를 가진 드롭다운이 표시되고, `Input`에 입력한 텍스트를 이름으로 가지는 폴더를 현재 디렉토리에 생성합니다.
* 2021-12-02:폴더 삭제 기능과 다른 곳을 클릭하면 header에 위치한 button들의 dropdown을 추가했습니다.