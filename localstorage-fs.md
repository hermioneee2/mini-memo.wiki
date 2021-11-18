localStorage API를 활용한 Mock file system
====

### _**!! Caution !!**_

* `localstorage-fs.js`에 있는 함수들은 inode index에 직접 작동하기 때문에 consistency check를 해주지 않으면 문제가 발생할 수 있음.
* 되도록이면 `memo-localstorage.js`의 wrapper를 사용하거나, `fs-pointer.js`의 `fsPointer`로 파일시스템에 접근할 것.

File system concept
----

[[https://github.com/hermioneee2/mini-memo/blob/main/resources/memo-localstorage.svg|fs-image]]

* File system = 실제 데이터를 저장하는 **파일**과, 파일들을 계층적으로 저장할 수 있는 **디렉토리**를 관리하는 시스템
* 각 파일/디렉토리는 하나의 inode로 표현이 된다.
  - 디스크 == inode의 array
  - 각 inode에 접근하기 위해 inode의 index를 알면 된다.
  - 파일의 inode는 실제 데이터를 저장.
  - 디렉토리의 inode는 하위 디렉토리와 하위 파일들의 inode index들을 저장.
  - 전체 파일시스템은 inode의 tree로 표현할 수 있다.

* 자세한 것은 CS330 렉처노트 ([파일&디렉토리](https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/courseware/undergraduate/OSTEP/39.File_and_Directories.pdf), [파일 시스템 구현](https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/courseware/undergraduate/OSTEP/40.File_system_Implementation.pdf) 참조)(_권영진 교수님 감사합니다!!!!!!_)


Implementing file system with Node.js and localStorage API
----

* localStorage는 (JSON 인코딩된) JS 오브젝트만을 저장할 수 있다.
* JSON 인코딩 : circular reference는 제대로 저장되지 않음. -> inode index로 referencing
* 디자인
  - 현실의 디스크 == JS의 array
  - inode == JS object로 표현
    * 편의를 위해서 inode가 parent directory의 inode index를 가지도록 함
    * file inode는 `name`과 실제 데이터에 해당하는 `data` 필드를 가짐. `data` 필드에는 하나의 오브젝트를 저장.
    * directory inode는 하위 디렉토리와 파일들의 inode index를 저장하는 `children` 필드를 가짐. (array of number)


Basic interfacing with localStorage
----

`fsList` : (inode object) || (empty) 들의 array를 나타내는 name으로 사용

`load_fs()`, `store_fs()`: 로컬 스토리지의 `"local-fs"`값에 접근하여 fsList를 받아온다.

`check_fs()` : `"local-fs"` 값을 확인해서 파일시스템이 존재하는지 확인

`init_fs()` : 파일시스템이 없으면 만든다. (root 디렉토리 포함)

`new_file(name, parent, data)` : 새로운 file inode를 만듬.
  - `name`: string
  - `parent`: inode index (int)
  - `data`: any object

`new_directory(name, parent)` : 새로운 directory inode를 만듬.
  - `name`: string
  - `parent`: inode index

> `new_file`과 `new_directory`로 만든 inode는 `fsList`의 적절한 index에 넣어주어야한다.

`get_new_id()` : `fsList`에 inode를 새로 넣을 수 있는 index를 하나 리턴함.
  - 중간에 empty 있을 시 해당 index 리턴, 혹은 fsList.length 리턴


Accessing files
----

`read_file(id)` : 해당 inode index에 있는 파일 inode 리턴
  - `id`: inode index (int)
  - 파일이 아닐 경우 `NotFileError` throw

`write_file(id, file)` : 해당 inode index에 주어진 파일 inode 저장
  - `id`: inode index (int)
  - `file`: inode object
  - 주의 : id에 원래 있었던 inode를 무시하고 덮어씀

`write_file_data(id, data): 해당 inode index에 있는 파일 inode의 data만 바꿔서 저장
  - `id`: inode index (int)
  - `data`: any object

`remove_file(id)`: 해당 inode index에 있는 파일 삭제
  - `id`: inode index (int)


Accessing directories
----

`read_directory(id)`: 해당 inode index에 있는 디렉토리 inode 리턴
  - `id`: inode index (int)
  - 디렉토리가 아닐 경우 `NotDirectoryError` throw

`write_directory(id, directory)`: 해당 inode index에 주어진 directory inode 저장
  - `id`: inode index (int)
  - `directory`: inode object

`add_file_to_dir(id, new_file)`: 해당 inode index에 있는 directory inode의 하위 파일을 추가함.
  - `id`: inode index (int)
  - `new_file`: inode object
  - `new_file`의 inode index는 자동으로 지정해줌.
  - 주의: `new_file`이 file inode object인지 검사하지 않음.

`add_dir_to_dir(id, new_dir)`: 해당 inode index에 있는 directory inode의 하위 디렉토리를 추가함.
  - `id`: inode index (int)
  - `new_dir`: inode object
  - `new_dir`의 inode index는 자동으로 지정해줌.
  - 주의: `new_dir`이 directory inode object인지 검사하지 않음.

`remove_directory(id)`: 해당 inode index에 있는 디렉토리 삭제.
  - `id`: inode index (int)