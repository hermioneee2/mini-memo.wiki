Post Component
=====

- 메모 전반을 관리하는 component
- 하위 ListItem component로부터 메모 각각을 받아와 총합하여 MainApp component로 보내는 역할을 함
- List Component와 다르게 메모를 display하는 방식이 list가 아니라 포스트잇 형식이다.

PostItContainer
-----

- MainApp component로부터 PosItPresenter component로 showCheckbox, checkedItemHandler, setTrue, setId, memoOrderedList를 props로 받아서 전달해줌

PostItPresenter
-----

- 깔끔한 코드 배분을 위해 PostItItem의 디자인과 로직은 PostItItem을 따로 만들어서 구현하고, 본 PostIt에서는 List의 `renderItem`으로 필요한 데이터를 전달.
- UI관련해서는 전체 정렬을 `grid={{ gutter: 16, column: 4 }}`로 구현.
- UI에 display할 memo들의 datasource를 memoOrderedList 함수로부터 받아온다. memoOrderedList 함수는 사용자가 선택한 옵션에 맞춰서 memo를 정렬해서 리턴해주는 함수이다. 즉, 사용자가 이름순으로 정렬되는 옵션을 클릭하면 memoOrderedList에서 memo를 이름순으로 정렬하여 리턴해준다. 
- PostItPresenter는 memoOrderedList로부터 Sorted된 memo를 datasource로 받아와 <PostItItem> component에 memo Object를 하나씩 보내준다. 이 과정에서 PostItItem에 props로 memo의 title, content, id 그리고 showCheckbox, checkedItemHandler, setTrue, setId를 건네준다.




