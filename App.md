# Introduction
App.js file is the starting point of this program.

# Edit History
* 2021-11-03: It is designed to call components from the component folder, for examples Header, List, PostIt, etc.
* 2021-11-08: 윤님이 delete 구현하시면서 header에서 누르는 아이콘에서 list로 onClick event를 전달해주기 위해 header 파일에 다른 component들을 추가하는 방식으로 변경. 따라서 본 app.js는 header와 다른 compoent가 있는 <MainApp />만을 부름.
* 2021-11-12: 현재 App.js는 본 프로젝트의 핵심이 되는 MainApp component를 불러오고 index.js 파일에 Document element들을 보내주는 역할을 함.