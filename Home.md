Welcome to the Seminar5 Server wiki!

API 명세서

BASE URL : https://localhost:8080/api

* [로그인](로그인)
* 회원
  * [회원 조회](회원조회)
  * [회원 가입](회원가입)
  * [회원 정보 수정](회원정보수정)
  * [회원 탈퇴](회원탈퇴)

HTTP 상태 코드

|Code|Name|설명|
|----|----|----|
|200|Ok|요청을 성공적으로 처리했습니다.|
|201|Created|새 자원을 저장했습니다.|
|204|No Content|요청을 성공적으로 처리했지만 컨텐츠를 제공하지 않습니다.|
|400|Bad Request|서버가 요청을 이해하지 못하고 있습니다.|
|401|UnAuthorized|인증이 필요합니다.|
|403|Forbidden|요청을 거부하고 있다. 권한이 없습니다.|
|404|Not Found|자원, 페이지를 찾을 수 없습니다.|
|500|Internal Sever Error|내부 서버 오류|
|503|Service Unavailable|일시적으로 서비스를 사용할 수 없습니다.|