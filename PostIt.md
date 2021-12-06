PostIt Component
=====

- 메모 전반을 관리하는 component
- 하위 `PostItDirItem`, `PostItItem` component로부터 폴더와 메모 각각을 받아와 총합하여 `MainApp` component로 보내는 역할을 함
- `List` Component와 다르게 메모를 display하는 방식이 list가 아니라 포스트잇 형식이다.

index
-----
- props: `storeData`, `showCheckbox`, `checkedItemHandler`

- MainApp component로부터 `storeData`, `showCheckbox`, `checkedItemHandler`를 props로 받아서 `PostItDirItem`, `PostItItem`으로 전달해줌

- 깔끔한 코드 배분을 위해 PostItItem의 디자인과 로직은 `PostItItem`을 따로 만들어서 구현하고, 본 `PostIt`에서는 `List`의 `renderItem`으로 필요한 데이터를 전달.
- UI관련해서는 전체 정렬을 `grid={{ gutter: 24, column: 4 }}`로 구현.
- UI에 display할 memo들의 `datasource`를 `dataManage`의 dirList와 memoList로부터 불러와 하위 컴포넌트에 전달. 
- directory의 parent를 추적하기 위해 set이라는 변수를 생성.
-  `PostItDirItem`과 `PostItItem` component에 memo와 dir Object를 하나씩 보내줌. 이 과정에서 `PostItDirItem`에는 props로 folder의 `name`, `set`, `uid`, `showCheckbox`, `checkedItemHandler`를, `PostItItem`에는 props로 memo의 `title`, `content`, `id` 그리고 `showCheckbox`, `checkedItemHandler`를 건네줌.




