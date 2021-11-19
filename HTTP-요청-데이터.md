
### GET 쿼리 파라미터
***

전달 데이터
* username=hello
* age=20

쿼리 파라메터는 URL에 다음과 같이 '?'를 시작으로 보낼 수 있다. 추가 파라미터는 '&'로 구분된다.
>  `http://localhost:8080/request-param?username=hello&age=20`

### POST 파라미터 전달
***

특징
* content-type : 'application/x-www-form-urlencoded'
* 메시지 바디에 쿼리 파라미터 형식으로 데이터를 전달한다. 
  >username=hello&age=20


