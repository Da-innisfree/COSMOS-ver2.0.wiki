### 1xx(정보) : 요청을 받았으며 프로세스를 계속 진행

### 2xx(성공) : 요청을 성공적으로 받았으며 인식했고 수용
- 200(OK) : 요청 성공
- 201(created) : 요청이 성공하였으며 그 결과 새로운 리소스 생성(일반적으로 POST, PUT)
- 204(No Content) : body에 응답 내용이 없지만 헤더는 의미가 있을수도 있음

### 3xx(리다이렉션) : 요청 완료를 위해 추가 작업 조치가 필요

### 4xx(클라이언트 오류) : 요청의 문법이 잘못되었거나 요청을 처리할 수 없음
- 400(Bad Request) : request 형식이 틀렸을 경우
- 401(Unathorized) : 리소스 접근 권한이 없을경우(인증)
- 403(Forbidden) : 해당 리소스에 접근하는 것이 허락되지 않을 경우(401차이점 은 서버가 클라이언트가 누구인지는 알고 있음)
- 404(Not Found) : 존재하지 않는 URL
- 405(Method Not Allowed) : 존재하지 않는 request method(GET, HEAD제거 불가 하며 이 에러 코드 리턴 불가)
- 406(Not Acceptable) : request의 Accept header에 설정한 MIME 타입이 지원 불가능한 경우 
- 414(URI Too Long) : 요청한 URI가 너무 긴경우

### 5xx(서버 오류) : 서버가 명백히 유효한 요청에 대한 충족을 실패
- 500(Internal Serve Error) : 서버에서 에러가 방생한 경우에 설정되는 기본 상태 코드
- 501(Not Implemented) : 서버에서 지원되지 않으므로 처리할 수 없음
- 502(Bad Gateway) : 서버가 요청을 처리하는 데 필요한 응답을 얻기 위해 게이트웨이로 작업하는 동안 잘못된 응답을 수신했음을 의미
- 503(Service Unavailable) : 외부 서비스가 현재 멈춘 상태 이거나 이용할 수 없는 서비스인 경우
- 504(Gateway Timeout) : 서버가 게이트웨이 역활을 하고 있으며 적시에 응답을 받을 수 없을 경우(대게 인터넷상의 서버 간의 네트워크 오류이거나 실제 서버의 문제)
  
조회/갱신/삭제할 대상이 없는 경우에는 404 Not Found 응답  
추가 중 에러 발생시 500 Internal Serve Error 응답   
추가/갱신 삭제시 204 No Content? 201 Created? 응답  
조회 대상이 있을 경우 200 Ok 응답  