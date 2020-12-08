# 웹 앱 개발:예약서비스 1/4







## 자바스크립트

### 배열

- 하나의 배열 안에 다양한 타입의 자료구조를 넣을 수 있다.
- push() 메서드로 뒤에서부터 추가할수도 있다.



### 배열에서 소개된 함수

- Array.push() : 뒤에서부터 값 추가

- Array.concat(): 파라미터의 값을 추가해주지만 불변성이다.

  > 항상 해당 함수가 원본을 변하게 하는지 아닌지 유의하자.

- [...ArrayName , ~~~] : ArrayName배열의 기존 값들을 가져온다는 의미이다.

- Array.forEach(){} : 파라미터는 공식문서 참고, 각 원소에 대해 forEach()에서 지정한 함수를 수행한다.

- Array.map(function) : foreach()와 구조가 유사한데 다만 map함수 참조하는 기존의 배열은 그대로 두고 각 요소에 대해 일괄로 함수처리를 한 다음 새로운 배열을 리턴한다.



### 객체

- js의 객체는 key, value 형식으로 되어있다.
- for in 문을 사용하면 key값들을 가져온다.



### 객체에서 소개된 함수

- Object.keys(객체이름) : 객체의 키값을 배열로 리턴한다. 앞선 배열함수들을 적용하여 다양하게 사용 가능하다.



### 기타 유용한 함수 및 문법

- typeof 객체 : 해당 객체의 타입을 알려준다.





## DOM api

### 공식 문서

- document. 에서 사용가능 : https://www.w3schools.com/jsref/dom_obj_document.asp
- elements.에서 사용가능 : https://www.w3schools.com/jsref/dom_obj_all.asp



### 자주 쓰는 속성 및 함수

- .innerHTML : 해당 노드의 html소스
- .innerText : 해당 노드의 텍스트 내용
- .innerAdjacentHTML("위치", "html String") : 첫번째 인자값으로 대상을 기준으로 어디에 넣을지 설정하고 두번째 인자를 HTML로 파싱해서 삽입한다.
- .tagName : 해당 노드의 태그이름

- .createElement, createTextNode, appendChild : 해당 노드에 특정 텍스트를 가진 새로운 자식 노드를 추가할때 사용하는 기능들
- insertBefore(a,b) : a를 잘라서 b 뒤에 넣는 COPY AND PASTE개념
- .closest("태그네임") : 해당 노드에서 가장 가까운 타깃태그노드를 반환
- .removeChild(노드) : 해당 노드에서 인자 노드를 삭제





## Ajax

- 대표적인 자바스크립트의 비동기 통신방법

  

### ajax 제공 함수 및 기능

- ajax load 이벤트에서 this.responseText를 통해 응답텍스트 호출. 타입은 string이기 때문에 JSON.parse()에 파라미터로 넣어서 json으로 변환가능





## 디버깅



### 크롬 개발자 도구

- 크롬 개발자 도구 공식 가이드 : https://developers.google.com/web/tools/chrome-devtools/?hl=ko#network
- 비동기 통신도 크롬 개발자 도구의 네트워크 탭으로 확인할 수 있다.
- 좌측 상단에 캡쳐를 통해 ms별로 어떤 데이터가 로딩됐는지 체크할 수 있다.(보통 성능 측정용)



### 헤더 분석을 위한 TCP IP

- 



## Web Animation

### SetInterval

- 지정한 시간마다 함수가 실행됨
- 정확한 시간간격으로 실행된다는 보장을 못함 > 비동기 작업이라 다른 작업이 생기면 우선순위가 밀림



### SetTimeout

- 정해진 시간 뒤에 1번만 실행됨
- 재귀적으로 짜서 일정한 시간동안 반복하며 어떤 로직을 수행할 수 있다. > 이것도 똑같이 정확한 시간을 안지킬수 있으나 매 순간 timeout을 조절하는 코드를 구현해 컨트롤이 가능하다.
- 먹히는 게 없이? 순차적으로 콜백의 함수들이 실행되며 반복을 구현할 수 있다.





### requestAnimationFrame

- setTimeout에서 재귀를 통해 일정한 간격으로 애니메이션을 구현하던 것을 좀 더 적확한 시간간격으로 실행되도록 애니메이션 맞춤형으로 만든 함수
- window.requestAnimationFrame(콜백함수) 를 통해 실행하여 콜백함수에서 스타일을 만지는 코드를 넣고 마지막에 재귀호출을 하여 반복한다.
- 애니메이션에서 거의 필수적으로 사용된다.





### Transition

- css의 속성에 자동으로 애니메이션을 주는 속성이다.
- 일부 속성은 PC의 하드웨어(CPU, GPU) 자원을 사용한다. > https://d2.naver.com/helloworld/2061385 참고
- css속성에서 <code>transition: 대상속성 Ns</code>  를 입력하면 대상 CSS값을 N초에 걸쳐서 애니메이션을 적용시킨다.

- 기본적으로 <code>transition [property] [duration] [timing-function] [delay]</code> 로 조정이 가능하다.

- https://thoughtbot.com/blog/transitions-and-transforms 를 참고
- ++ vender prefix : 메이저한 브라우저에서 실험적인 기능을 사용할때 타 브라우저들에게 해당 사실을 알려주기 위해 사용하는 접두사





## Web UI

### DOMContentLoaded

- 돔 로드가 완료되었다는 자바스크립트 이벤트
- 보통 DOMContendLoaded 이벤트가 발생 할떄, 함수를 통해 돔에 접근하는 것이 안전한 방법이다.



### Event 인자

- target : 이벤트 버빌리의 가장 마지막 최하위 요소를 반환(클릭된 요소 기준)
- currentTarget : 이벤트가 바인딩된 해당 엘리먼트를 반환



### 이벤트

- 이벤트 버블링 : 이벤트가 발생한 엘리먼트를 감싸고 있는 상위 엘리먼트로 올라가면서 이벤트 리스너가 있는지 찾는 현상
- 이벤트 캡쳐링 : addEventListener에서 <code>capture : true</code> 로 설정하는 것으로 대상 엘리먼트에서 하위로 내려가며 리스너가 있는지 찾는다.
- event.stopPropagation() : 실행즉시 이벤트 전파를 중단한다.
- 이벤트 delegation : 이벤트 대상의 부모 노드에 이벤트를 걸고 자식으로 찾아가서 (주로 target.ElementChild) 로직을 처리해 엘리먼트 하나하나에 모두 이벤트 리스너를 달 필요가 없게 만드는 기법이다.





### Templating

- html 템플릿에 서버에서 데이터를 받아와서 동적으로 돔을 생성하는 것
- html 템플릿에 데이터(주로 json) 을 할당할때 간단한 방법으로는 replace()함수를 써서 문자열을 처리하는 방법이 있다. > 체이닝 가능
- html 템플릿을 보관할때는 js에 담아두지 않고 크면 서버에서 요청하고 작으면 html에 숨겨둔다.(<code><script type="text/template"></code>)
- template literal : `사이에 문자열과 변수를 함께 혼용으로 사용할 수 있는 기법

- debugger 를 코느 내에서 사용하면 바로 브레이크 포인트 설정됨





## Spring

### 개요

- 모든 과정을 한꺼번에 해결 할 수 있는 가벼운 솔루션(스프링이 제공해주는 것들 중 원하는 것만 골라서 조립이 기능하기 떄문에)

  

### 이 과정에서 사용하는 스프링 기능

- spring-jdbc : 자바 jdbc를 쉽게 쓸 수 있는 기능
- spring-tx : 선언적 트랜젝션을 관리하는 기능
- spring-web : 웹 지향 통합 기능 제공
- spring-webmvc : springMVC 및 Rest 웹 서비스 구현을 제공하는 web-servlet 모듈



### 이 과정에서 지나가는 대표적 스프링 기능

- AOP : 
- 메시징 :



### 컨테이너

- 인스턴스의 생명주기를 관리하고 생성된 인스턴스들에게 추가적인 기능 제공
- 보통 스프링에서 BeanFactory로 IoC/DI에 대한 작업을 처리하고 발전형으로 ApplicationContext를 사용한다(AOP를 포함한 추가기능 보유)



### IOC

- 프로그램이 다른 프로그램의 흐름을 제어하는 것



### DI

- 의존성을 주입하는 방법
- Bean 설정 정보를 바탕으로 컨테이너가 자동으로 연결해주는 것
- 어노테이션을 통해 선언만 하면 자동으로 객체를 주입해줌





### @을 활용한 ApplicationConfig

- DI실행순서
  1. 파라미터를 가지지 않는 모든 bean 객체를 일단 다 생성한다.
  2. 이후 생성자 파라미터와 일치하는 bean객체가 존재하면 파라미터로 전달해서 객체를 생성한다.
  3. 전달받은 객체를 set함수를 통해 해당 bean에 주입한다. 



- 의문점
  1. AnnotationConfigApplicationContext(config클래스.class) 로 applicationContext 객체를 생성하는데 파라미터로 지정하지 않은 config클래스도 @Configuration이 있으면 인식하는거 같은데, 이럴거면 왜 파라미터로 지정해주는거?





### Spring JDBC

- jdbc의 사용을 편하게 자동화해준다.
- 사용 패키지
  1. org.springframework.jdbc.core : 템플릿 클래스와 다양한 콜백 인터페이스 및 관련 클래스
  2. org.springframework.jdbc.datasource : 데이터 소스에 접근을 쉽게 만들어주는 유틸리티 클래스, 자바ee컨테이너 테스트에 사용가능한 구현체 포함
  3. org.springframework.jdbc.object : rdbms 조회, 갱신, 저장 프로시저를 효율적으로 구현한 클래스 포함
  4. org.springframework.jdbc.support : SQL exception변환 기능과 일부 유틸리티 클래스 포함
- jdbcTemplate : core패키지에서 제일 중요한 클래스, jdbc를 열고 닫고 예외처리 등을 자동으로 해줌
- jdbcTemplate로 쿼리문 실행시 도움이 되는 클래스들
  1. NamedParameterJdbcTemplate : jdbc쿼리문에 파라미터를 넣을 때 더 가독성 있게 만들어줌
  2. SimpleJdbcTemplate : jdbcTemplate와 NamedParameterJdbcTemplate  에서 가장 빈번하게 사용되는 작업을 합쳐놓은 객체
  3. SimpleJdbcInsert : 쉽게 insert작업을 할 수 있게 해줌



### DTO(Data Transfer Object)

- 계층간 데이터 교환을 위한 자바빈즈
- 일반적으로 로직을 가지지 않은 순수한 데이터 객체임



### DAO(Data Access Object)

- 데이터를 조회하거나 조작하는 기능을 전담. 데이터베이스를 조작하는 일을 전담하는 것이 일반적인 목적이다.

- ConnectionPool : 커넥션 풀에서 미리 디비와 커넥션을 여러개 유지하고 있다가 클라이언트 요청이오면 커넥션 풀의 커넥션을 사용하고 빠르게 반납하는 구조.
- DataSource : 커넥션 풀을 관리하는 목적으로 사용하는 객체





## Spring MVC

### DispatcherServlet

- 프론트 컨트롤러로써 모든 요청을 여기서 우선적으로 받아 적절한 컨트롤러에게 할당한다.
- 내부 동작흐름
  1. 요청 선처리 작업
  2. HandlerExecuionChain 결정 및 실행
  3. 예외발생하면 예외처리 아니면 뷰렌더링
-  요청 전달시 사용된는 컴포넌트
  1. HandlerMapping구현체가 어떤 헨들러가 요청 처리할지 정보를 알고 있음
  2. HandlerExecutionChain 구현체느 실제로 호출된 핸들러에 대한 참조를 가지고 있음(무엇이 실행되어야 할지 알고 있는 객체)
  3. HandlerAdapter 실제 핸들러를 실행하는 역할

- 전체적인 상세컴포넌트는 강의자료 참고
- 요청 처리시 사용되는 컴포넌트
  1. ModelAndView 는 컨트롤러의 처리 결과를 보여줄 뷰와 뷰에서 사용할 겂을 전달하는 객체
  2. RequestToViewNameTranslator : 컨트로럴에서 적절한 뷰 오브젝트를 제공해주지 않으면 URL과 요청정보를 참고해서 자동으로 뷰 이름을 생성해준다.





### 주요 어노테이션

- @Configuration : 해당 클래스가 스프링 설정 파일임을 알림
- @EnableWebMvc : 웹에 필요한 빈들을 자동으로 설정 해줌, 하지만 기본설정 이외의 설정은 해당 클래스를 상속받아 메소드 오버라이딩 해야함

- @ComponentScan : Controller, Service, Repository, Component애노테이션이 붙은 클래스를 찾아 스프링 컨테이너가 관리함
- @Controller : 해당 클래스가 컨트롤러임을 명시
- @RequestMapping : 요청이 들어온 url을 분석하여 어느 컨트롤러가 담당할지 매핑시켜주는 어노테이션 





## 레이어드 아키텍쳐

- 컨트롤러에서 중복되는 부분(ex. 페이지는 다른데 요청하는게 같음)은 별도의 객체나 메소드로 분리한다.

- 비즈니스 메소드를 별도의 서비스 객체에서 구현하고 컨트롤러는 서비스객체를 사용함.

  



### 트랜젝션 필수요소

- 하나의 비즈니스 로직은 하나의 트랜젝션으로 동작 > 원자성을 가져야함(즉, rollback || commit 이 필요하다.)
- 일관성 : 항상 같은 결과가 나와야 함
- 독립성 : 트랜잭션은 서로의 연산에 끼어들 수 없다. 해당 트랜잭션이 끝나기 전엔 그 결과값을 사용할 수 없다,



### 레이어드 아키텍쳐의 구조

1. Presentation Layer : 컨트롤러 객체가 동작
2. Service Layer : 비즈니스 메소드를 가진 서비스 객체
3. Repository Layer : db에 접근하여 데이터를 조작하는 객체

- Presentation Layer와 나머지 Layer는 떼어내기 좋게 설정파일을 따로 관리하는게 좋다.

 