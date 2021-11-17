Memo Storage
===

📆 TODO
----

- [ ] 파일시스템 구조를 사용하는 방식으로 `memo-localstorage` 구현함. main에 merge 후 wiki 업데이트 필요.

Intro
---

- localStorage API를 이용하여 브라우저 로컬에서 메모들의 데이터를 가져오고, 저장하는 기능을 묶어놓음.

uid.js
---

- 각 메모의 unique id를 주기 위한 함수 정의
- `getNextMemoUid`만 사용하면 됨.
  * 메모를 생성할 때 `getNextMemoUid()`를 id attribute에 주면 됨.
- TODO: uuid 관련 라이브러리 사용하도록 리팩토링


memo-parse.js
---

`makeMemoObj`

- uid, title, content를 받아 정해진 형태의 Object를 생성.
- 자바스크립트엔 타입이 없으니, 메모 Object를 생성할 때에는 무조건 이 함수를 받아 사용하자.


memo-localstorage.js
---

`loadMemoList`

- 로컬스토리지에서 메모 오브젝트들의 리스트를 받아옴.
- List 컴포넌트에서 사용하는 것처럼 List에 대해서 functional하게 사용하면 좋을 것 같다.
  * [JS Array map 참고](https://yuddomack.tistory.com/entry/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-Array-map)

`storeMemo`

- title과 content를 받아서 메모 오브젝트를 만들고 그걸 로컬스토리지에 추가로 저장해줌.

`existingMemo`

- id를 입력받아 현재 localstorage에 그 id를 가진 메모가 존재하는 지 확인해줌. 존재하면 true, 없으면 false를 리턴.

`deleteMemo`

- id를 입력받아 현재 localstorage에 그 id를 가진 메모가 존재하면 localstorage에서 삭제해줌.

`modifyMemo`

- title과 content만 가진 memo Object와 id를 입력받음. localstorage에서 같은 id를 가진 memoObject를 찾아 title, content를 수정해줌.
- 2021-11-17: title, content 뿐만 아니라 마지막으로 수정된 시간도 memo Object에 포함되어서 입력받는다. 따라서 localstorage에서 같은 id를 가진 memoObject를 찾아 title, content, createdAt를 수정하여 메모가 마지막으로 수정된 시간도 업데이트 해준다.

`nameAscedingSort`

- 현재 localstorage에 존재하는 memolist를 load해서 name ascending order로 정렬해서 리턴함.

`nameDescedingSort`

- 현재 localstorage에 존재하는 memolist를 load해서 name descending order로 정렬해서 리턴함.

`timeAscedingSort`

- 현재 localstorage에 존재하는 memolist를 load해서 time ascending order로 정렬해서 리턴함.

`timeDescedingSort`

- 현재 localstorage에 존재하는 memolist를 load해서 time descending order로 정렬해서 리턴함.