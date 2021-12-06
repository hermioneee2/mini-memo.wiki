List Component
=====

- 메모 전반을 관리하는 component
- 하위 ListItem component로부터 메모 각각을 받아와 총합하여 MainApp component로 보내는 역할을 함

ListIt
-----
- props: `storeData`, `showCheckbox`, `checkedItemHandler`

- MainApp component로부터 storeData, showCheckbox, checkedItemHandler를 props로 받아서 list layout을 표시해줌.

- ListIt는 dataManage.dataList를 datasource로 받아와 type을 확인하고 파일과 폴더를 구분해 <ListItem>과 <ListDirItem> component에 보내줌. 이 과정에서 props로 memo의 title, content, id, time 그리고 showCheckbox, checkedItemHandler를 건네줌.

Edit History
=====
2021-11-12: Memo edit 기능을 추가하기 위해 ListItem component에 props로 setId, setTrue를 추가로 전달함. 

