## 프론트에서 파일 업로드

### form에서의 업로드

- <code><input type="file" name="uploadImg" accept="image/png>"</code> 와 같은 방식으로 업로드 가능하다.
- accept는 브라우저 지원범위가 좋진 않으니 caniuse.com 같은 데서 체크하자. 이 속성을 통해 사용자가 업로드한 파일을 필터링할 수 있다.
- 일반적으로 form으로 전송하면 www-form-urlencoded로 전송되지만 파일을 업로드하면 이름만 날아가니 form태그에 enctype 속성을 multipart로 지정해야 한다.
- 실제로는 다른 데이터와 별도로 파일 업로드만 먼저 하는경우도 많다.



### Ajax에서 파일 업로드

- 마찬가지로 multipart양식을 사용한다.
- FormData를 사용해서 업로드한다.
- 예시 코드는 다음과 같다.

```javascript
var oData = new FormData(form 돔 노드);
oData.append("myfile", myblob , "filename.txt");
// 세번째 파라미터는 Content-Disposition 헤더 내부에 전달할 파일이름
```



### 유효성 검사

- 특정 파일만 업로드가 가능하도록 처리할 수 있다.
- accept속성도 사용가능하다 지원범위가 적다
- file input 태그에 change 이벤트 리스너를 달면 해당 객체에 접근이 가능하다. 그 객체의 타입이나 크기를 확인 할 수 있으므로 직접 체크해서 유효성 검사를 할 수 있다.



### 이미지 썸네일

- 보통 이미지를 서버에 전송하고 응답값을 받은 후에 썸네일을 출력한다. 하지만 편의상 이미지를 실제 서버에 올리기 전에 createObjectURL을 사용해서 보여주는 방법도 있다.

``` javascript
 const elImage = document.querySelector(".thumb_img");
 elImage.src = window.URL.createObjectURL(image);
```

- 위의 코드를 실행하고 나면 썸네일을 포함한 dom에는 blob:http:~ 로 접근하는 이미지태그가 만들어진다.
- createObjectURL에는 더 다양한 활용법이 있으므로 공부해보자



## 로깅

### 개요

- 정보를 제공하는 로그를 생성하는 활동
- 문제가 발생했을때, 그 문제를 재현하게 함으로써 원인파악시간을 단축할 수 있다. 시스템이 구동되면서 발생하는 모든 자취를 기록으로 남길 수 있다.



### SLF4J

- 이전 플로젝트에서 공부했던 로깅 라이브러리의 레퍼런스(급) 인터페이스



### logback

- log4j만든 제작팀에서 만든 후속 로깅 라이브러리
- 사용하려면 logback.xml 파일 설정을 해야 하는데 log4j2.xml 설정파일이랑 양식이 거의 같다.



### 로거 설정파일


#### < Pattern > 양식

``` xml
<Pattern>%d{HH:mm} %-5level %logger{36} - %msg%n</Pattern>
```

- %logger : 로거의 이름 축약해서 출력
- {36} : 최대 자릿수
- %-5level : 로그 레벨을 5의 고정폭값으로 출력
- %msg : 사용자가 지정한 메시지 출력
- %n : 줄바꿈
- %d{HH:mm} : 시간출력



#### Log Level

- trace, debug, info, warn, error 
- 오른쪽으로 갈수록 심각한 정보





## 백엔드에서 파일 업로드 & 다운로드

- HttpRequest 자체에서는 멀티파트를 파싱하는 기능이 없으므로 아파치의 commons-fileupload같은 라이브러리를 사용해야 한다.
- MultipartResolver Bean을 추가해 해당 객체가 제공하는 메소드를 사용해서 inputStream을 파싱해야 한다.







## 프론트 개발자 로드맵

### 로드맵

1. 자바스크립트 학습 : 변수형, 스코프, 콜스택, 객체와 배열, 프로그래밍 설계, js 클린코드, 디버깅
2. 웹 브라우저에 대한 학습 : HTTP, 프론트백엔드간의 R&R, Dom과 이벤트,  
3. 어드밴스드 웹 개발 : 유지보수가 좋은 패턴, 디자인, 비동기 테크닉, 유닛 테스트, 함수형 프로그래밍