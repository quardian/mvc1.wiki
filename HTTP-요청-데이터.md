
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

### API 메시지 바디 - 단순 텍스트
***
* HTTP message body에 데이터를 직접 담아서 요청
  * HTTP API에서 주로 사용, JSON, XML, TEXT
  * 데이터 형시은 주로 JSON 사용
  * POST, PUT, PATCH

* HTTP 메시지 바디의 데이터를 InputStream을 사용해서 직접 읽을 수 있다.
```java
protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

        String title = "HTTP BODY STRING";
        StringBuffer bodyHtml = new StringBuffer();

        String fmtTag  = "<p>%s=%s<p/>";
        String fmtLine = "<p>------------------%s------------------<p>";

        bodyHtml.append( String.format(fmtLine, "HTTP BODY STRING -- START") );

        ServletInputStream is = request.getInputStream();
        String messageBody = StreamUtils.copyToString(is, StandardCharsets.UTF_8);

            bodyHtml.append( String.format(fmtTag, "messageBody", messageBody) );

        bodyHtml.append( String.format(fmtLine, "HTTP BODY STRING -- END") );

        ServeltUtils.writeHtml( response, title, bodyHtml.toString() );
    }
```



