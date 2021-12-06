ListDirItem Component
=====

- 목록형 디스플레이에서 하나의 폴더에 해당하는 컴포넌트
- 아이콘, 폴더 제목, 메모 내용의 요약을 표시한다
- `ListIt` 컴포넌트에서 활용

index
-----

- props: `storeData`, `name`, `set`, `uid`, `time`, `showCheckbox`, `checkedItemHandler`


- `name`,`timeString`,`showCheckbox`,`bChecked`,`checkHandler`,`changeHandler`를 `ListDirItemPresenter에 전달함.

- `timestring`은 메모가 마지막으로 수정된 날짜 + 시간을 리턴하는 값. 화면에 display할 때 사용자가 알아보기 쉽도록 raw time data를 수정해줌.

- `showCheckbox`는 checkbox를 보여줄지 말지를 담고있는 boolean state.

- `bchecked`는 현재 checkbox가 check되어있는지 아닌지를 담고있는 boolean state.

- `checkHandler`는 checkbox가 check되어 있으면 bchecked를 true로 설정하고, check되어 있지 않으면 bchecked를 false로 설정하는 react hook에 의해 생성된 함수.

- `onChange`는 directory가 변할 때 현재 directory를 dataManage를 통해 update 해주는 함수.



ListDirItemPresenter
-----

- props: `name`, `time`, `showCheckbox`, `bchecked`, `checkHandler`, `changeHandler`


- 폴더의 name과 마지막으로 수정된 시간을 리턴해서 화면에 display하는 역할을 함.
- 사용자가 delete 버튼을 눌러서 showCheckbox state가 true가 되면 화면에 checkbox를 띄움.
- 사용자가 폴더를 click하면 폴더 안으로 들어가 새로운 화면을 띄움.
- back to previous folder 버튼을 만들어 현재 directory의 부모 directory로 돌아갈 수 있게 만듦.