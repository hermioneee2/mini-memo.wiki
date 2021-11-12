List Component
=====

- 메모 전반을 관리하는 component
- 하위 ListItem component로부터 메모 각각을 받아와 총합하여 MainApp component로 보내는 역할을 함

ListContainer
-----

- MainApp component로부터 ListPresenter component로 showCheckbox, checkedItemHandler, setTrue, setId를 props로 받아서 전달해줌

ListPresenter
-----

- memo-localstorage에 있는 loadMemoList 함수를 통해 Memo들을 load한다. 이를 datasource로 ListItem component에 메모 각각을 넣어준다.
이 과정에서 ListItem에 props로 memo의 title, content, id 그리고 showCheckbox, checkedItemHandler, setTrue, setId를 건네준다.


2021-11-12: Memo edit 기능을 추가하기 위해 ListItem component에 props로 setId, setTrue를 추가로 전달함. 

