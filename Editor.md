Editor Component
=====

EditorContainer
-----

- Modal display로 만들어진 편집기 화면을 on/off 하는 역할.
- `App` 컴포넌트의 state인 showEditor를 받아 isOpen으로 사용, 이를 `EditorPresenter`에 넘겨주어 모달의 on/off를 제어한다.
- `App` 컴포넌트의 state `showEditor`를 `false`로 바꾸는 함수 `modalClose`를 받아, 저장과 닫기를 할 때 모달을 off시킨다.
  * `atSave`: 저장할 때 호출, `memo-storage` 모듈의 `storeMemo`를 이용해 메모 오브젝트를 저장한 후 모달을 off
  * `atCancel`: 저장 없이 편집기를 닫을 때 호출. 모달을 off.