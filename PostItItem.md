## bChecked
* 각 메모별로 bChecked라는 flag를 가지고, 이 플래그로 checkbox의 checking 여부를 결정.
* 이 체크박스가 변경되었을때의 이벤트는, onChange일때 checkHandler를 불러서 플래그를 on/off하고, 또 header에서 넘겨받은 checkedItemHandler로 해당하는 uid와 플래그를 인자로 사용하여 함수를 부름. (이 함수가 불리면 플래그에 따라 delItems의 리스트가 변경됨.) 