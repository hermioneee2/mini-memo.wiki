High-level API for managing memo data in `localStorage`
====

Introduction
----

* 메모 앱의 데이터는 브라우저가 종료된 후에도 유지되어야함
* 추가적으로 폴더 구조의 분류 또한 지원해야 함
* 브라우저의 `localStorage` API를 활용하여, 파일시스템과 같은 디렉토리 구조를 가지는 메모 데이터 저장 라이브러리를 구현함
* 하단의 function들의 인자로 주어지는 fsPointer인 p는 대부분 디렉토리에 해당하는 fsPointer object임.
  - `MainApp`의 `cwd` 상태 인자를 주로 받아서 활용.


Implementation
-----

* 브라우저 로컬 스토리지에 가상의 파일 시스템을 구축하는 [`localstorage-fs`](https://www.npmjs.com/package/@systemop/localstorage-fs) 라이브러리를 활용함.
* [메모 = 파일, 메모 폴더 = 디렉토리]로 취급
* 메모의 생성/수정/삭제 시 해당하는 파일을 찾아 생성/수정/삭제
* 디렉토리의 생성/삭제 시 현재 폴더에서 해당하는 디렉토리르 찾아 생성/삭제



Initialization
----

`loadMemoRoot()`: 메모 디렉토리에서 최상위 디렉토리에 대한 포인터를 불러옴.


Accessing information
----

`loadMemoFileList(p)`: 주어진 디렉토리 하위의 파일들의 fsPointer array를 리턴
  - 디렉토리 하위에 존재하는 "메모"(memo object)가 필요할 경우 이 함수가 아닌 `loadMemoListFromPointer`를 사용.

`loadMemoListFromPointer(p)`: 주어진 디렉토리에 속한 메모들의 object들의 array를 리턴
  - 이 함수로 주어지는 array의 원소가 바로 memo object에 해당함
  - 예시: `loadMemoListFromPointer(cwd)[0].title`로 목록 첫 번째 메모의 title 접근

`addMemoFileToPointer(p, name, memodata)`: 주어진 디렉토리 하위에 메모 파일을 추가함.
  - `p`: fsPointer object
  - `name`: string
  - `memodata`: memo object

`modifyMemoFileByUId(p, uid, memodata)`: 주어진 디렉토리 하위에 속한 메모 중, UID가 일치하는 메모를 찾아 그 내용을 덮어씌움.
  - `p`: fsPointer object
  - `uid`: int
  - `memodata`: memo object

`addDirToPointer(p, name)`: 주어진 디렉토리 하위에 새로운 디렉토리를 만듬
  - `p`: fsPointer object
  - `name`: string

`deleteMemoFileByUId(p, uid)`: 주어진 디렉토리 하위에 속한 메모 중, UID가 일치하는 메모를 찾아 삭제함.
  - `p`: fsPointer object
  - `uid`: int