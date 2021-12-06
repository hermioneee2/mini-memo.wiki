BreadCrumb component
=====
- List/Post-it layout 위 folder hierarchy와 현재 folder name을 나타내는 component
- cwd(Current Working Directory)를 받아 hierarchy tree를 그려 render 해줌.

index
-----
- props: `cwd`

- `mainApp`으로부터 cwd(Current Working Directory)를 받아 `BreadCrumbPresenter`에 전달해주는 역할을 함.

BreadCrumbPresenter
-----
- props: `cwd`

- `setHierarchy`: 현재 cwd를 받아서 hierarchy의 맨 처음에 넣고, parent가 존재하면 recursive하게 실행함. Parent가 없는 root node에 도달하면 "Home"으로 표시.

