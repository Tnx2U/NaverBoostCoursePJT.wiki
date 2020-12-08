## 웹 프로그래밍을 위한 프로그램 언어들

### 생각해보기

- 프론트 엔드부터 서버 개발까지 한 가지 프로그래밍 언어를 사용하여 개발한다면 어떤 언어를 사용하는 것이 좋을까요?

  > 상황에 따라 많이 다를거 같은데, 범용성과 생태계를 생각하면 javascript?

- 다양한 라이브러리, 쉬운 개발, 읽기 쉽고 적은 코드를 장점으로 한다면 어떤 언어를 사용하는 것이 좋을까요?

  > python....?(c++ 라이브러리들, 코드가 짧아서 디버깅하기 쉬움, 진입장벽도 낮음)

- 프로그래밍 언어에게 좋은 커뮤니티가 있다는 것은 어떤 장점을 가질까요?

  > 집단지성이 활발해지므로, 거대한 정보 생태계가 생성된다.



# HTTP

### 개요

- 서버와 클라이언트가 인터넷상에서 데이터를 주고 받기 위한 프로토콜(통신규약)

  

### 특징

- 무상태(stateless) : 서버와 클라이언트가 상시 연결된 상태가 아니고 연결이 끊어지면 클라이언트의 정보를 저장하지 않음
- 장점 : 서버와 클라이언트가 항상 연결상태인게 아니라서 최대 연결수보다 훨씬 많은 요청응답을  처리할 수 있음. 불특정 다수를 상대로 효율이 좋음
- 단점 : 장점의 원인(stateless)이 단점의 원인. 연결을 끊어버리면 클라이언트의 이전 상황을 몰라서 쿠키같은 정



### URL(Uniform Resource Locator)

- 인터넷 상의 자원 위치
- 특정 웹 서버에 접근하기 위한 경로나 주소
- Rest API 와 DDD의 기반이 되는 표현법



### HTTP의 연결

- 요청과 응답으로 구성되며 각 메시지에는 헤더와 바디로 구성
- 요청의 종류는?
- http method : GET(가져오기), POST(게시), PUT(전체수정), PATCH(부분수정), DELETE(삭제)
- 연결 방식은?(추가 공부)
- 3-way handshake : TCP연결을 초기화
- 4-way handshake : TCP연결을 종료



### 생각해보기

- HTTP에 S가 붙은 HTTPS 는 어떤 용도로 사용되는 건가요? HTTP와 무엇이 다른가요?

  > 뒤에 붙는 S는 SSL(secure socket layer)을 통해 보안인증이 된 웹사이트를 의미
  >
  > 최근엔 TLS라고 하는 더 강화된 기술도 있는듯





## 브라우저의 동작

### 참고 사이트

- https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/



### 브라우저의 상위 레벨 구조

![img](https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/layers.png)

출처 : https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/ [^이미지 출처]



### 렌더링 엔진

#### 실행 순서(WebKit 기준)

1. HTML과 CSS를 파싱하여 각각, DOM트리와 CSSOM트리를 생성한다.

   > HTML은 렌더링을 DOM을 표현하고, script에 의해 DOM트리는 동적으로 변화한다.

2. 생성된 두 트리를 조합하여 렌더링 트리를 생성한다.

3. 해당 렌더링 트리를 기반으로 트리의 각 노드의 기하학을 계산해서 뷰포트 내에 box model을 생성한다.

4. 레이아웃이 완료되면 화면에 그리는 페인팅 작업을 수행한다.

   > 이 때 ,성능 최적화가 가능하다. 레이아웃을 새로 해서 계산을 다시 하는 것을 reflow, 완성된 렌더 트리를 새로 그리는 것을 repaint라고 하는데, 같은 시각적 결과물이라도 reflow 대신 repaint로만 끝나게 만들면 레이아웃을 새로 하는 비용을 아낄 수 있다.



### 가상 돔

- vue나 react에서 사용하는 기술인데, 가상돔에 변경사항을 먼저 적용시키고 실제 돔이랑 비교해서 reflow를 한번에 일괄 처리한다.
- 동적인 변화가 많은 사이트일수록 더 효율적이 좋다고 한다.



### 생각해보기

1. 우리가 흔히 브라우저 탐색을 할 때 스크롤을 하거나, 어떤 것을 클릭하면서 화면의 위치를 바꿀 때, 브라우저는 어떻게 다시 화면을 그릴까요?

   > 렌더트리의 구조가 바뀐다면 ReFlow, 바뀌지 않는다면 Repaint를 통해 최종 display가 변경된다.

2. 위에서 표현된 그림처럼 다시 렌더링 되지 않을까요? 

   > 항상 새로 리렌더링 하는것은 아니다. css의 color 처럼 색상변경마 하는 경우 reflow를 하지 않는다.





## 브라우저에서의 웹 개발

### meta 태그

#### 개요

- 웹 서버와 웹 브라우저간 상호 교환되는 정보 정의에 사용
- head태그 내부에 사용하는 특수태그로서 문서의 키워드와 개요, 문서 자체의 특성에 대해 정의



#### 속성

- http-equiv = "항목명" : 해당 html문서가 헤더와 함께 서버에 전송됬을때, 서버에 ㅁ여령ㅇ르 내리는 속성
- content = "정보값" : meta 정보의 내용을 지정
- name = "정보 이름" : meta 정보의 이름을 지정



#### 예시

```html
<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
```

```html
<meta name="Keywords" content="Web, html, 웹 표준" />
```



### script태그의 실행순서

- 기본적으로 html파싱 중에 script태그를 만나면 파싱을 멈추고 스크립트 파일을 다운받은 후 해석한다.
- 그래서 사용자 경험 개선을 위해 body태그 뒤쪽에 script태그를 배치한다
- async속성을 사용하면, html파싱과 스크립트 파일 다운로드를 병행한다. 다만, 스크립트 실행시에는 멈춰야 한다.
- defer속성을 사용하면 html파싱을 완전히 끝낸 후 스크립트를 해석한다.(다운로드는 async처럼 미리 병행한다.)





## 웹 서버

### 개요

- 클라이언트가 요청하는 HTML 혹은 리소스를 전달하는 소프트웨어 및 컴퓨터



### 생각해보기

1. 네이버, 구글과 같은 검색을 할 수 있는 사이트에서는 검색어를 입력하면 검색어가 포함된 웹 페이지 목록을 보여줍니다. 네이버와 구글은 검색어가 포함된 웹페이지를 어떻게 알 수 있었을까요?

   > 사용자가 검색엔진을 사용하기 전에 meta태그의 키워드와 문서 내용을 통해 미리 색인을 만들어 놓는다. 만든 색인을 기반으로 검색 결과를 개제한다.





## WAS

### 미들웨어

- 기존에는 클라이언트의 많은 로직이 있었는데, 배포가 너무 잦아지고 보안이 나빳음
- 클라이언트와 디비를 연결하는 미들웨어가 비즈니스 로직을 수행하여 이를 해결



### WAS(web application server) 개요

- 일종의 미들웨어로 웹 클라이언트 요청 중 웹 업플리케이션이 동작하도록 지원함



### 역할

- 프로그램 실행환경 디비 접속 기능을 제공
- 여러 트랜젝션을 관리
- 비즈니스 로직을 수행
- 기타



### WAS와 웹 서버

- was도 보통 웹 서버 기능을 내장
- 하지만 보통 현업에서는 웹 서버가 정적인 일을 처리하고, 기능별로 동적인 작업은 기능별 was에게 맡김(장애극복 목적)





## HTML

### 레이아웃 태그

- header
- section
- nav
- footer
- aside



![img](https://cphinf.pstatic.net/mooc/20171231_41/15146999078486r8Pv_JPEG/5086.HTML5PageLayout_2.jpg)



## CSS

### 우선순위 결정(cascading)

- CSS는 여러가지 스타일정보를 기반으로 최종적으로 경쟁에 의해서 스타일이 반영됨
- inline > internal == external 순으로 우선순위를 가진다.
- 완전히 동일한 위치에서 동일한 문법으로 같은 객체로 가리키면 나중에 선언한 것이 선택
- 더 구체적으로 표현한 선택자의 css가 먼저 적용됨
- id > class > element



### 선택자

- 자손 : 공백
- 자식 : >
- n번째 자식요소 : tag1 > tag2:nth-child(n) {}



### em

- 크기를 지정하는 표현법
- 자신의 부모의 폰트크기에 *(N)em 만큼 처리를 해주는 방식



### 사용방법

1. inline
2. internal
3. external



### 생각해보기

- 구글에서는 어떻게 사용할까

  > 메인페이지 기준 3가지 방법을 모두 사용함. 적절한 스타일을 적절한 방식으로 불러오는게 관건인듯





## 엘리먼트가 배치되는 방식

### 대표적인 배치 방식

- display
- position
- float



### display

1. block : 가장 일반적인 방식이고 위에서 아래로 블럭 쌓듯이 쌓음
2. inline : 한줄로 나열하다가 줄이 다 차면 다음 줄로 내림, 엘리먼트의 가로세로 길이를 지정해도 안먹힌다.



### position

- display보다 다양한(특별한) 배치를 하기 위한 속성, 

- 속성 종류
  1. static : 순서대로 배치되는 기본값
  2. absolute : top/left/right/bottom으로 배치하며 static이 아닌 상위 엘리먼트가 기준이 된다. 기준점이 없으면 body를 기준점으로 삼는다.
  3. relative : 원래 자신이 위치해야 할 곳을 기준으로 top/left/right/bottom으로 배치
  4. fixed : 뷰포트(전체화면)의 좌측 맨위를 기준으로 동작



### float

- 공중에 붕 띄워서 좌우에 배치

- clear  :  값에 left, right, both를 입력하면 해당 float가 취소된다.
- float를 적용시키면 붕 떠서 부모가 해당 자식 엘리먼트를 인식하지 못한다.
- 부모 엘리먼트에게 overflow : auto를 지정하면 자식으로 인식한다.



### 기타

- block 엘리먼트의 크기는 기본적으로 부모의 크기만큼 가짐

- box-sizing으로 padding을 컨트롤 할 수 있다. box-sizing을 border-box로 설정하면 padding이 커져도 박스 자체가 커지진 않는다.(padding이 너어어무 크지만 않다면...)

- ```css
  list-style : none;   /*list의 .을 삭제*/
  ```

- 좀 더 반응형에 유용하도록 하려면 크기 단위를 px대신 %주는 것도 좋다.



## Servlet 

### 개요

- 자바 웹 어플리케이션의 구성요소 중 동적인 처리를 담당
- Was에서 동작하는 자바 클래스이며 HttpServelt클래스를 상속받음



### 버전

- 3.0spec 이상에서는 web.xml을 사용하지 않고 어노테이션을 사용
- 3.0spec 미만에서는 web.xml을 사용



### 생명주기

- Servlet은 객체 생성 > 초기화 > 서비스 > 삭제와 같은 라이프사이클이 있음
- 각 라이프사이클의 파트가 실행될 때, 함수를 오버라이딩하는 것으로 해당 라이프사이클의 타이밍에 접근 가능
- was는 해당 서블릿이 호출되면 메모리에 해당 서블릿 객체가 있는지 체크 > 있으면 서비스, 없으면 초기화
- was가 종료되거나 웹 어플리케이션이 갱신되면 destroy()메소드가 실행

- service()메소드는 클라이언트 요청이 HTTP method중 어느 것인지 확인하여 해당 메소드에 맞는 함수를 호출



### Request, Response

#### 요청과 응답

- 클라이언트가 was에게 요청을 하면 HttpServletRequest와 HttpServletResponse 객체를 생성하여 서블릿에게 전달한다.



#### HttpServletRequest

- 요청에 대한 모든 정보(쿠키, 파라미터, 헤더, URL)에 대한 정보를 담고 있다.


## serialVersionUID의 존재 이유와 직렬화

### 개요 

- JVM의 메모리에 상주되어 있는 객체 데이터를 바이트 형태로 변환(직렬화)하거나 바이트형태의 데이터를 객체로 변환하여 JVM에 상주시키는 작업(역직렬화)

 ### 장점

- csv, json, 이진 직렬화같은 다른 직렬화방법도 있지만 자바 직렬화는 자바에 맞춰져 있어서 복잡한 구조의 객체도 타입을 신경쓰지 않고 직렬화 할 수 있다

### 서블릿에서의 직렬화

- 서블릿 기반의 was에서 세션을 파일로 저장, 세션 클러스터링, db저장 하기 위해서 사용한다.
- 또한 작성한 서블릿 객체를 톰캣을 비롯한 웹 서버에 전달할 때도 바이트 전송으로 직렬화하여 전송한다.

### 그래서 SerialVersionUID란?

- 자바는 타입에 민감하기 때문에 해당 클래스가 사용자가 변환하려 하는 클래스가 맞는지 uid를 가진다.
- uid는 사용자가 지정할수도 있고 지정하지 않으면 해시를 한 결과값을 가진다
- 멤버변수의 타입 하나라도 변하면 해시값인 uid가 달라져버려서 사용하지 못하게 된다
- 위와 같은 문제처럼 타입변경에 유연성을 가지기 위해 서블릿은 디폴트값인 1L로 serialVersionUID를 직접 세팅한다. 이러면 멤버를 조금 바꾸어도 문제가 없다(하지만 지양해야 한다.)





## 서블릿의 존재 이유와 MVC패턴

- 존재이유 : 기존의 웹 서버와는 다르게 WAS에서 클라이언트의 요청을 동적으로 처리해주기 위해 존재한다.
- mvc(model, view, controller)패턴중 컨트롤러의 작업을 담당하며, 요청에 대한 동적인 비즈니스 로직을 수행한다.
- 기존의 웹 서버에는 없는 웹 컨테이너(여기선 서블릿 컨테이너)에 의해 관리된다.
- mvc 패턴 : 구성요소를 모델, 뷰, 컨트롤러로 구분하는 디자인 패턴. 사용자의 요청을 컨트롤러가 받아서 모델을 통해 데이터를 가져오고 시각적인 표현을 담당하는 뷰를 제어해 사용자에게 리턴한다. 주요 특징은 컨트롤러는 나머지 둘에 대해 알고 있어야 하지만 나머지 둘은 자기 자신에 대한 정보만 알고 있어야 한다는 것이다.





## Builder 패턴

#### 개요

- 생성자 인자가 많은 객체의 생성을 깔끔하게 하기 위한 디자인 패턴이다.

- 기존에도 점층적 생성자 패턴이나 자바빈 패턴 등이 있지만 각자 문제점이 있었다.(생성자가 너무 많이 생김, setter떡칠 등)

- 만들고자 하는 객체전용 빌드 클래스를 생성하고 setter와 build 함수를 제공하도록 구현한다.

``` java
// 선언부
public class PersonBuilder {
    private String name;
    private Integer age;
    private String nickName;

    public PersonBuilder setName(String name) {
        this.name = name;
        return this;
    }

    public PersonBuilder setAge(Integer age) {
        this.age = age;
        return this;
    }

    public PersonBuilder setNickName(String nickName) {
        this.nickName = nickName;
        return this;
    }

    public Person build(){
        Person person = new Person(name, age, nickName);
        return person;
    }
}

//호출부
PersonBuilder pb1 = new PersonBuilder();
Person person = pb1.setName("현욱").setAge("27").setNickName("Tnx2U").build();
```