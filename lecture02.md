# DB연결 웹 어플리케이션







## 자바스크립트

### 개요

- 웹 브라우저에서 지원하는 fe표준으로 쓰이는 개발 언어




### 비교연산

- ==와 === 비교 : ==는 자동으로 양변의 타입을 맞춰준다. ===는 타입이 다른지 검사한다.



### 타입

- 다이나믹 타입: 자바스크립트는 문장이 실행될 떄 타입을 할당한다.
- typeof(), toString.call(), isArray() 함수로 타입을 검사할 수 있다. (추가 검색 해보자)



### 반복문

- 성능개선을 위해서 다음과 같은 방식을 쓰기도 한다. 

```
for(var i=0; len = arr.length; i < len; i++){}
for(var i=arr.length; i > 0; i--){}
```

- 편의성이 좋은 forEach, 순회에 좋은 for-of, 객체탐색에 좋은 for-in등이 있다.



### 문자열

- 문자와 문자열이 같은 타입임
- split, replace, trim과 같은 문자열 함수가 많이 있음



### 함수

- 함수호출문과 함수선언문의 파라미터 수가 같지 않아도 실행된다.

- 함수를 변수에 할당하는 방식으로 하면 해당 변수가 먼저 사용될 경우 undefined처리 되지만, 함수 표현식으로 선언하면 함수로 인식해서 사용 가능하다(호이스팅) 

  >  자바스크립트는 전체 함수에 대한 내용을 한 번 훑는다. 변수면 해당 변수의 선언문만 끌어올리지만 함수면 전체를 끌어올린다.

- 함수의 인자괄호가 비어 있더라고 함수 내부에서 <code>arguments[n]</code> 의 형태로 호출영역에서 입력한 인자를 가져올 수 있다. > 그런데 이게 썩 좋은 방법이 아니다. 인자값의 크기를 측정하는 것과 같은 상황에서만 쓰자



### 함수 호출 스택

- 함수의 호출 관계를 call stack으로 관리
- 함수를 너무 연속적으로 호출하면 call stack이 꽉 차서 문제 발생



### windows객체(setTimeout)

- windows는 전역객체라서 생략 가능



> 컴퓨터 새로고침으로 windows객체 ~ forwad까지 정보가 날아감...



## JSP

### redirect

- 303요청으로 header에 url을 담아서 클라이언트가 해당 url로 다시 요청하게 만듬



### forward

- 기존 서블릿의 request, response 객체를 유지하면서 url을 변경하지 않고 다른 서블릿에 추후 작업을 맡기는 것
- response에 setAtrribute를 통해 데이터를 저장해 넘길 수 있다.
- forward주소는 RequestDispatcher 객체를 생성하면 할당한다.







## Scope

### 대표 Scope

- Application : 웹 어플리케이션이 종료될 때까지 변수가 유지되는 스코프
- Session : 웹 브라우저별로 별도의 변수(세션)로 관리하여 여러개의 요청이 들어와도 유지되는 스코프 
- Request : forward를 사용하는 것처럼 페이지를 넘나들어도 제출response를 하기 전까지 유지되는 스코프
- Page : 해당 페이지 내에서만 사용가능





### Page scope

- jsp에서 pageContext라는 내장 객체로 사용가능
- 지역변수와 거의 유사하나 EL표기법을 위해 사용되기도 한다.





### Request Scope

- WAS가 http요청을 받아서 웹 브라우저에게 응답할 때까지 변수값을 유지하고자 할 때 사용한다.
- 앞서배운대로 request의 setAttribute(), getAttribute()로 사용한다.

- forward에서 값을 유지하고자 할때 사용한다.

- redirect된 경우에는 이동된 페이지로 url이 바뀌면서 새로운 요청으로 새로운 request객채를 생성하기 때문에 사용이 불가능하다.



### Session Scope

- 하나의 브라우저 내에서 여러개의 탭이 공유할 변수공간으로 사용한다.
- JSP에서는 Session내장 변수를 사용하고 서블릿은 getSession()함수로 객체를 가져와서 사용한다.

- 한 클라이언트가 여러개의 요청에 대해 공통으로 유지할 정보를 담기 위해 사용된다.





### Application Scope

- 어플리케이션이 시작되고 끝날때까지 유지되며, 모든 클라이언트가 공용으로 사용한다.
- 따라서 모든 클라이언트가 공통으로 사용하는 값을 넣어둔다.
- jsp는 application내장객체를 쓰고 서블릿은 getServletContext()메소드로 객체를 호출한다.





### EL(Expression Language)

- jsp 기본 문법을 보완하는 표현언어
- 디자이너와 같은 사람들이 jsp에서 비즈니스 코드를 좀 더 편하게 보게 만들기 위해 있음
- <code><%@ page isELIgnored = "true" %></code> 로 EL무시 가능



### JSTL(JSP Standard Tag Library)

- jsp페이지에서 조건문, 반복문 등을 html tag 형태로 작성할 수 있게 해준다.
- prefix로 가져온 문법을 커스텀 태그에 할당한다.
- set, remove로 지정한 스코프에 변수를 생성,제거한다.
- if로 조건(else는 없음) 혹은 choose when으로 스위치 조건 
- forEach 로 반복
- import로 다른 JSP를 포함할수 있다 > 이걸로 header, footer를 재사용 가능할 듯
- redirect도 가능
- out을 사용해서 printWriter객체에 직접 출력할 값을 지정할 수 있다.
- 이외에도 커스텀 태그도 지원한다.





## MySQL

### 데이터베이스 

- 데이터를 효율적으로 관리하여 여러 프로그램이 접근할 수 있도록 만드는 데이터의 집합
- 특성 : 실시간 접근성, 계속적인 변화, 동시 공유성, 내용 참조



### DBMS 

- 데이터베이스를 관리하는 소프트웨어, 정의기능 & 조작기능 & 제어 기능을 가진다.
- 데이터 관리의 효율성이 좋지만 비싸고 데이터베이스 관리는 어렵고 복잡하다.





## SQL

### DML(데이터 조작어)

- select, insert, delete, update로 구성



### 몰랏던 자주쓰는 명령어

> desc : description의 약자로 해당 테이블의 구조에 대해 설명
>
> concat() : 문자열 조합 명령어
>
> LPAD, RPAD(문자열, 10, 문자) : 문자열의 왼쪽 오른쪽에 문자열이 10개가 안되면 문자를 채워줌
>
> MOD() : 나머지 함수
>
> cast(exp as type) : 형변환



### 함수별 NULL 취급

- count(*) : null을 포함해서 계산
- count() : null을 제외하고 계산
- avg() : null을 제외하고 계산
- min,max() : null을 제외하고 계산





### DDL(데이터 정의어)

- 테이블을 생성, 변경(컬럼을 추가, 삭제), 삭제하는 명령어
- 테이블을 대상으로 CREATE, ALTER, DROP을 사용할 수 있고, ALTER에서 내부 컬럼을 대상으로 ADD, CHANGE, DROP으로 컬럼을 추가,변경,삭제할수 있다.



### CHAR와 VARCHAR의 차이

- CHAR는 고정 길이라서 길이가 다양한 문자열이 오면 메모리 낭비가 생긴다.
- VARCHAR의 경우 가변 길이라서 입력된 문자열 길이만큼의 메모리를 가진다.







## Maven

- CoC(Convention over Configuration : 설정편의관습?)을 만들어주는 도구
- 빌드, 패키징, 문서화, 테스트 및 리포팅, git, 등을 쉽게 하도록 도와줌
- 가장 큰 장점은 의존성 라이브러리 정리. xml파일에 기재해서 관리하는데 마치, npm의 package.json과 유사하다.



### JDBC

- 자바와 DB를 연결하기 위한 도구





## API

### REST API

- RESTFUL한 구조를 가지는 api
- HTTP의 URL로 어떤 리소스를 어떻게 하길 요청하는지 표현할 수 있다.
- 실제 완벽한 REST API는 uniform interface의 문제로 만들기 어렵기에 대부분 web api를 사용한다.
- 관련된 개념이니 DDD에 대해서도 공부해보자.



### WEB API

- uri로 정보의 자원을 표현한다.
- 자원에 대한 행위를 http메소드로 표현한다.
  1. GET, POST(삽입), PUT(수정) , DELETE
- 위의 함수 이외에도 PATCH, HEAD, TRACE, OPTION등이 있으니 알아보자.(근데 자주 사용하지 않는다 카더라...)
- 기본적으로 url을 표현할때 경로에 동사를 사용하지 않는다.(행위에 대한 표현은 함수로만)

- 언더바는 사용하지 않고 하이픈은 가독성을 높일때만 사용한다. 소문자만 사용한다.
- 상태코드에 대해서도 공부해놓자.


## WAS와 웹서버의 차이

- 웹 서버 : 아파치서버처럼 http 요청을 받아서 처리해주는 정적인 서버
- WAS : 톰캣처럼 웹 서버에 웹 컨테이너가 추가되어 동적인 처리를 할 수 있는 서버
- WAS를 두고 웹 서버도 쓰는 이유 : 두 개의 사용목적이 다름. 정적인 처리에는 웹 서버가 더 효율적이다.


## 자바의 stream
- for, foreach를 대신해서 복잡한 반복 로직을 수행할 수 있는 람다기반 기술
- 기본적으로 맵핑 > 필터링 > 결과 생성 의 순서를 따른다.
- [참고 사이트](https://futurecreator.github.io/2018/08/26/java-8-streams/)
