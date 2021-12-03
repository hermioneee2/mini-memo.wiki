활용한 네이버 오픈 API: https://developers.naver.com/docs/common/openapiguide/apilist.md#%EB%8B%A8%EC%B6%95url

메모를 쓰면서 URL이 너무 길어질 경우 자연스럽게 단축 기능을 사용하게 되는 유저 시나리오를 구상하여 단축 URL 기능을 선택하게 되었음.
https://developers.naver.com/docs/utils/shortenurl/#node-js를 통해 URL 요청함.

* 네이버에 localhost:3000으로 애플리케이션을 등록하여 받은 클라이언트 아이디와 패스워드로 URL 단축을 요청
* 단축할 URL의 경우 src-component-Editor-index.js에서 사용자 인풋을 받아 src-store-urlStore.js의 longUrl 값을 변경하고 requestShortenedUrl을 통해 단축URL을 요청
* 요청받은 값은 다시 src-store-urlStore.js에 저장되고,  src-component-Editor-EditorPresenter.js를 통해 사용자에게 보여짐
