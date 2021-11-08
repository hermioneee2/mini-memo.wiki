ListItem Component
=====

- 목록형 디스플레이에서 하나의 메모에 해당하는 컴포넌트
- 아이콘, 메모 제목, 메모 내용의 요약을 표시한다
  * TODO 디자인에 맞춰서 업데이트
- `List` 컴포넌트에서 활용

ListItemContainer
-----

props: `title`, `content`

- title과 content를 그대로 ListItemPresenter에 전달.
- TODO: title, content뿐만이 아닌 앞으로 확장될 메모 오브젝트를 전달하기 위해 리팩토링 필요.


ListItemPresenter
-----

props: `title`, `content`

- `<div>`로 목록형 아이템을 실제로 표현.
- TODO: Container와 마찬가지로 앞으로 확장될 메모 오브젝트를 표현하기 위해 리팩토링 필요.

- `const style` : 목록형 아이템 하나의 size, margin 등을 정의함.
  * css를 다른 파일에 한번에 모아서 표현할 수 있으면 좋을 것 같다.