localStorage API를 활용한 Mock file system
====

File system concept
----

* File system = 실제 데이터를 저장하는 **파일**과, 파일들을 계층적으로 저장할 수 있는 **디렉토리**를 관리하는 시스템
* 각 파일/디렉토리는 하나의 inode로 표현이 된다.
  - 디스크 == inode의 array
  - 각 inode에 접근하기 위해 inode의 index를 알면 된다.
  - 파일의 inode는 실제 데이터를 저장.
  - 디렉토리의 inode는 하위 디렉토리와 하위 파일들의 inode index들을 저장.
  - 전체 파일시스템은 inode의 tree로 표현할 수 있다.

* 자세한 것은 CS330 렉처노트 ([파일&디렉토리](https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/courseware/undergraduate/OSTEP/39.File_and_Directories.pdf), [파일 시스템 구현](https://oslab.kaist.ac.kr/wp-content/uploads/esos_files/courseware/undergraduate/OSTEP/40.File_system_Implementation.pdf) 참조)(_권영진 교수님 감사합니다!!!!!!_)


Implementing file system in localStorage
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

`load_fs`, `store_fs`: 로컬 스토리지의 `"local-fs"`
