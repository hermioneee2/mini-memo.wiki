List Component
=====

- 메모 전반을 관리하는 component
- 하위 ListItem component로부터 메모 각각을 받아와 총합하여 MainApp component로 보내는 역할을 함

ListContainer
-----

- MainApp component로부터 ListPresenter component로 showCheckbox, checkedItemHandler, setTrue, setId, memoOrderedList를 props로 받아서 전달해줌

ListPresenter
-----

- UI에 display할 memo들의 datasource를 memoOrderedList 함수로부터 받아온다. memoOrderedList 함수는 사용자가 선택한 옵션에 맞춰서 memo를 정렬해서 리턴해주는 함수이다. 즉, 사용자가 이름순으로 정렬되는 옵션을 클릭하면 memoOrderedList에서 memo를 이름순으로 정렬하여 리턴해준다. 
- ListPresenter는 memoOrderedList로부터 Sorted된 memo를 datasource로 받아와 <ListItem> component에 memo Object를 하나씩 보내준다. 이 과정에서 ListItem에 props로 memo의 title, content, id 그리고 showCheckbox, checkedItemHandler, setTrue, setId를 건네준다.


2021-11-12: Memo edit 기능을 추가하기 위해 ListItem component에 props로 setId, setTrue를 추가로 전달함. 

