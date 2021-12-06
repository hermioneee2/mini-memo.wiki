Introduction
=====
- editor와 그 modal을 담당하는 component

index
-----

- props: `storeEditor`, `storeData`, `storeUrl`

- Modal display로 만들어진 편집기 화면을 on/off 하는 역할.

  * `atSave`: 저장할 때 호출, `memo-storage` 모듈의 `storeMemo`를 이용해 메모 오브젝트를 저장한 후 모달을 off
  * `atCancel`: 저장 없이 편집기를 닫을 때 호출. 모달을 off.
  * `atModify`: 메모를 수정하고 편집기를 닫을 때 호출. 모달을 off.

EditorPresenter
-----
- props: `storeEditor`, `storeData`, `atSave`, `atModify`, `atCancel`, `setURLQuery`, `urlStore`,

- Editor를 직접적으로 관리하여 memo를 생성, 수정하는 기능을 함.
- `dataManage`를 사용해 memoObj를 생성했으며, 이 안에는 사용자가 입력한 memo의 title과 content 정보가 들어있음.

  * `onSave`: 사용자가 Editor에서 메모의 제목과 내용을 입력한 후 save 버튼을 누르면 메모를 저장함. 이 때, 만약 memo가 이미 존재하던 것이면 수정하고, 새롭게 추가되는 것이면 localstorage에 저장함.

EditorComponent
-----
- React Quill editor를 불러오고, 툴바 구성을 설정하는 역할.
- `CustomToolbar` 하단에 위치한 toolbar에 존재하는 기능을 설정. bold, italic, underline 이외에도 크기 조절, 서체 변경 등을 추가할 수 있음.
- `EditorComponent` React-Quill을 불러오는 본체.
  * `modules`: Toolbar 이외에도 clipboard, history 등 기타 기능을 변경할 수 있음.
  * `formats`: Editor에 기본 text 이외에 어떤 object들이 올 수 있는지 설정.
  * `theme`: 기본 theme은 snow로 되어있으며, `react-quill/dist/quill.snow.css` 경로에서 css파일을 수정하여 editor의 UI를 변경 가능.
  * link를 입력할 때 "https:" 를 추가하지 않으면 동작하지 않는 부분을 방지하기 위해 본 library의 sanitize 함수를 수정함.

Edit History
=====
*2021-11-12: Editor에 memo를 수정하고 저장하는 기능을 추가하기 위해 MainApp으로 부터 id를 props로 받아온다. 
*2021-11-12: atModify function을 추가함. 이는 memo를 수정하는 함수로 memo id를 통해 memo를 localstorage로부터 식별한다.
*2021-11-12: onSave function을 수정함. 기존 onSave function은 메모를 그저 저장하기만 하고, 수정하는 기능이 없었음. memo-localstorage.js에 존재하는 existingMemo 함수를 통해 memo가 현재 localstorage에 존재하는지 확인하고, 만약 존재하면 기존 메모를 수정했고, 존재하지 않는다면 새롭게 메모를 추가했음.

참고자료:
[클립보드에 텍스트 복사하기](https://velog.io/@hjy8697/%ED%81%B4%EB%A6%BD%EB%B3%B4%EB%93%9C%EC%97%90-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%B5%EC%82%AC%ED%95%98%EA%B8%B0)
