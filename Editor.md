Editor Component
=====

EditorContainer
-----

- Modal display로 만들어진 편집기 화면을 on/off 하는 역할.
- `App` 컴포넌트의 state인 showEditor를 받아 isOpen으로 사용, 이를 `EditorPresenter`에 넘겨주어 모달의 on/off를 제어한다.
- `App` 컴포넌트의 state `showEditor`를 `false`로 바꾸는 함수 `modalClose`를 받아, 저장과 닫기를 할 때 모달을 off시킨다.
  * `atSave`: 저장할 때 호출, `memo-storage` 모듈의 `storeMemo`를 이용해 메모 오브젝트를 저장한 후 모달을 off
  * `atCancel`: 저장 없이 편집기를 닫을 때 호출. 모달을 off.



Quill
-----
- React Quill editor를 불러오고, 툴바 구성을 설정하는 역할.
- `CustomToolbar` 하단에 위치한 toolbar에 존재하는 기능을 설정한다. bold, italic, underline 이외에도 크기 조절, 서체 변경 등을 추가할 수 있다.
- `EditorComponent` React-Quill을 불러오는 본체.
  * `modules`: Toolbar 이외에도 clipboard, history 등 기타 기능을 변경할 수 있다.
  * `formats`: Editor에 기본 text 이외에 어떤 object들이 올 수 있는지 설정한다.
  * `theme`: 기본 theme은 snow로 되어있으며, `react-quill/dist/quill.snow.css` 경로에서 css파일을 수정하여 editor의 UI를 변경할 수 있다.
