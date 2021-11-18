fsPointer: Pointer-like wrapper for localstorage-fs inodes
====

!! Caution !!
----

* memo를 로컬스토리지에서 load, save 하는 기능은 `memo-localstorage.js`에 정의한 wrapper function을 사용하는 것이 안전함.
* `MainApp` 컴포넌트에 `fsPointer` 오브젝트인 `cwd`를 상태 인자로 관리함.
  - 해당 cwd에 접근할 때에는 field를 최대한 사용하지 말고, 이 파일 내에 정의된 wrapper function을 사용할 것.


Introduction
----

* `localstorage-fs` 모듈의 함수를 이용하여 inode index 단위로 파일 시스템에 접근하는 것은 위험함.
* 또한 메모 앱에서 "현재 위치한 (보고있는) 디렉토리"를 상태로 유지해야할 필요가 있음.
* `fs-pointer.js`는 이러한 목적을 위한 `fsPointer` constructor와 관련 함수를 제공.
  - inode index에 직접 접근하지 않고 상위/하위 폴더와 파일에 접근하는 wrapper 제공
* fsPointer에 직접 접근하지 말고, 하단의 helper function들을 사용할 것.


----------


Constructing the Root pointer
----

`get_root_pointer()`: 최상위 디렉토리에 해당하는 fsPointer를 리턴함.
* fsPointer를 처음 생성할 때 이 함수를 사용.


Searching child by name
----

`child_file_pointer(fp, name)`: 해당 디렉토리 포인터 하위의 파일들 중 해당 이름을 가지는 파일에 대한 포인터를 리턴
  - `fp`: fsPointer object
  - `name`: string

`child_dir_pointer(fp, name)`: 해당 디렉토리 포인터 하위의 디렉토리 중 해당 이름을 가지는 디렉토리에 대한 포인터를 리턴
  - `fp`: fsPointer object
  - `name`: string


File system modifying fns
----

`add_file_to_pointer(fp, filename, filedata)`: 포인터에 해당하는 디렉토리 하위에 주어진 파일 이름과 파일 데이터를 가지는 파일을 추가함.
  - `fp`: fsPointer object
  - `filename`: string
  - `filedata`: any object

`add_dir_to_pointer(fp, dirname)`: 포인터에 해당하는 디렉토리 하위에 주어진 이름을 가지는 디렉토리를 추가함.
  - `fp`: fsPointer object
  - `dirname`: string

`remove_pointer(fp)`: 포인터에 해당하는 파일 혹은 디렉토리를 삭제함. 성공 여부에 해당하는 boolean 리턴
  - `fp`: fsPointer object

`update_data_file_pointer(fp, filedata)`: 포인터에 해당하는 파일의 데이터를 주어진 데이터로 덮어씌움
  - `fp`: fsPointer
  - `filedata`: any object


--------

fsPointer constructor
-----

`const fsPointer(id)`: inode index에 해당하는 fsPointer를 만든다.
* fsPointer를 통해 리턴되는 오브젝트 설명
  - `type` : `"file", "directory", "error"` 중 하나
  - `name`: filename / dirname
  - `id` : inode index. 파일 밖에서 사용하지 말 것
  - `parent()`: 이 fsPointer의 상위 디렉토리의 fsPointer를 리턴.
  - `children()`: 이 fsPointer에 속한 파일과 디렉토리들의 fsPointer의 array를 리턴.
  - `files()`: 이 fsPointer에 속한 파일들의 fsPointer의 array를 리턴.
  - `dirs()`: 이 fsPointer에 속한 디렉토리들의 fsPointer의 array를 리턴.
    > file의 fsPointer에 대해서는 `children(), files(), dirs()` 함수가 `"error"` type을 가지는 fsPointer를 리턴.

