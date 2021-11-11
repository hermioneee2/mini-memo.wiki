## PostItPresenter
* 깔끔한 코드 배분을 위해 PostItItem의 디자인과 로직은 PostItItem을 따로 만들어서 구현하고, 본 PostIt에서는 List의 `renderItem`으로 필요한 데이터를 전달.
* UI관련해서는 전체 정렬을 `grid={{ gutter: 16, column: 4 }}`로 구현.