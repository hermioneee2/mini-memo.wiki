Description
---
* 편집기에서 단축 URL을 요청하는 기능과 관련된 파일이다. 요청한 URL과 응답하는 단축 URL 모두 여기에 저장되며, 요청도 여기서 수행한다.

observable: {longUrl, shortenedUrl}
---

* longUrl: 유저가 요청한 단축하고자 하는 URL로서, editor-index.js에서 유저 인풋을 받아 여기에 저장한다.
* shortenedUrl: 요청을 받아온 단축 URL이다.

action: {setLongUrl, setShortenedUrl, requestShortenedUrl}
---

* setLongUrl: longUrl을 설정할 수 있다.
* setShortenedUrl: shortenedUrl을 설정할 수 있다.
* requestShortenedUrl: `axios.get("http://localhost:3031/getURL"`로 네이버 API를 통해 URL을 요청한다. 성공한 경우 successMsg를 실행하고, 실패한 경우 failMsg를 실행한다.