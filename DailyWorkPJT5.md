## [2020/11/22(일)]

### 수행 내역

- PJT5 강의시청 및 요약([위키링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/wikis/lecture05))

> - [시작] ~ [Session을 이용한 상태정보 유지하기] 까지 시청 및 요약







## [2020/11/23(월)]

### 수행 내역

- PJT5 강의시청 및 요약([위키링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/wikis/lecture05))

> - [Session을 이용한 상태정보 유지하기] ~ [PJT5 종강] 까지 시청 및 요약



- PJT5 요구사항 분석

> - PJT5 프로젝트 영상과 문서를 분석



- Argument Resolver와 Interceptor 기능 테스트([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/8d85ecb28b0a0ed84ac42b2a9bd5eb225b0ef68e))

> - Argument Resolver 기능을 테스트하기 위해 argumentresolver 패키지를 생성하고 테스트
> - 구현 및 테스트 단계는 다음과 같다.
>   1. argumentresolver 패키지 생성
>   2. HeaderInfo. 클래스를 생성
>   3. HeaderMapArgumentResolver 클래스를 생성하고 HeaderInfo일 경우의 인자를 제공하도록 함수 구현
>   4. WebMvcContextConfiguration 에서 addArgumentResolvers를 오버라이드하여 HeaderMapArgumentResolver를 등록
>   5. ReservationController에서 테스트 후 코드 삭제
> - Interceptor 기능을 구현하고 테스트.
> - 과정은 다음과 같다.
>   1. Interceptor 패키지 생성
>   2. LogInterceptor 클래스를 생성
>   3. WebMvcContextConfiguration 에서 addInterceptors를 오버라이드하여 LogInterceptor를 등록
>   4. 기존의 기능들의 controller view 관계를 로그로 확인.



### 작업 예정

- 예약 페이지 구현(백엔드 우선)







## [2020/11/24(화)]

### 수행 내역

- GET api/reservations 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/d7603e1877faf2ffd15e3c99fd91d722857628bc))

> - reservation은 기존의 comment, product 기능들과 다른 테이블을 사용하고 연관관계가 적다고 생각해 서비스를 구분하였다. 따라서, 컨트롤러, 서비스, dao를 모두 새로 만들었고 생성된 파일은 다음과 같다.
>   1. ReservationApiController
>   2. ReservationService, ReservationServiceImpl
>   3. ReservationInfoDao, ReservationInfoDaoSqls
> - 요청 json데이터에 해당 예약정보의 displayInfo를 가져오는 부분은 ProductService 를 재활용하였다.



- 함수명 리펙토링([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/28329c942c74539f43c6695c72e02ae9b137d496))

> - 기존의 컨트롤러의 함수들은 명사형 네이밍 컨벤션을 사용하고 있었는데 동사형으로 수정하였다.
> - 본래 함수의 네이밍 컨벤션은 동사의 camelCase가 일반적이긴 하지만 강의에서 명사형을 사용하여 조사해본 결과, rest api를 다루는 컨트롤러의 경우 요청받은 url의 이름을 본따 명사형으로 짓는경우도 있는것 같다.
> - 하지만 일반적으론 동사형을 사용하는 것 같고, 멘토님에게도 동사형을 추천받아 수정하였다. 
> - 네이밍 컨벤션을 단순히 따라 쓰는 것이 아니라 **왜 그렇게 사용하는지 이유를 파악**하고 선택하는 습관의 필요성을 느꼈다.
> - 추가적으로 불필요한 import 구문도 삭제했다. 사용하지 않아도 import 하는 것만으로 많은 리소스를 사용하는 것 같진 않으나, 지저분해지기도 하고 클래스 이름은 같지만 출처가 다른 import의 경우 혼선을 초래할 수 있다고 한다.



- POST api/reservation 일부 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/d03b013e6b61a3dea4f0771d342f7264e5f0af18))

> - 처음으로 spring을 사용해 데이터를 insert하는 기능을 개발한다.
> - 단순히 get요청처럼 가져오는것보다 훨씬 복잡한 문제가 있었는데 대표적인 것이 **사용자 입력을 위한 DTO와 디비를 위한 DTO의 변환** 문제였다.
>   - jdbcTemplate를 활용해 손쉽게 insert를 만들기 위해서는 해당 테이블과 동일한 dto가 필요하다. 하지만 사용자로부터 입력받기위한 dto는 해당 조건을 만족시키지 못했다.
>   - 결국 각각의 dto를 별도로 만들어야 하고, 이것을 쉽게 변환시켜줄 방법이 필요했다.
> - 이번 커밋에는 포함되지 않았지만 dto를 다른 dto로 데이터 맵핑을 손쉽게 해주는 방법을 찾던 중 **정적 팩토리 메서드** 에 대해 공부하고 적용하게 되었다.
>   - 이팩티브 자바에서 소개된 방법이라고 하는데 사용 코드를 보면 <code>ReservationInfo reservationInfo = ReservationInfo.from(reservationParam);</code> 이렇게 직관적인 코드를 짤 수 있다는게 가장 큰 장점이다.
>   - ReservationInfo 클래스에 static으로 from메소드를 만들고 파라미터로 변환전  객체를 받아 생성자or set()함수로 객체를 생성해 리턴하는 패턴이다. 
>   - 본래 코드리뷰때 피드백밷은 빌더패턴을 사용할까 했었는데 서비스레이어에서 사용하는 위의 구문이 너무 직관적이고 예뻐보이는데다가 별도의 빌더클래스를 작성할 필요도 없어 채택하게 되었다.





## [2020/11/25(수)]

### 수행 내역

- POST api/reservations 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/663d4c80c81d67216d44381a6b84a24fa7bc22e5))

> - 어제에 이어서 예약정보를 디비에 입력하는 기능을 만들었다.
> - 정적 팩토리 메서드를 통해 데이터를 변환하는데 성공하고 테스트를 완료하였다. 그리고 dto에 대해 추가적인 공부를 하면서 몇가지 알아낸 것이 있다.
>   - 강의에선 데이터를 맵핑하기위한 모든 객체를 DTO로 통일했지만 실제론 entity라는 개념이 있는것 같다. 디비 테이블과 동일한 데이터는 entity에 맵핑하고, 사용자 요청에 맞는 데이터 양식은 dto에 맵핑하는것이 일반적인것 같다.
>   - 이렇게 두가지로 구분한다면 슬슬 불어나는 dto 패키지를 구분해줄 필요성이 있을 것 같다.
>   - Entity to DTO(DTO to Entity)로 검색해보니 정적팩토리 메서드를 쓰더라도 해당 메서드 안에서 ModelMapper같은 기능을 사용해 좀 더 손쉽게 데이터포맷전환이 가능한 것 같다.
> - 이번 기능은 요청의 body와 리턴의 body에 양식이 거의 같으면서도 미묘하게 다른데, 이런 경우도 dto를 새로 만들어야 하는지 의문이 생겼다 > 추후 멘토님께 질문예정





- sql, dto 패키지 분리([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/cdeb9b961815e14abd68bddd29f8a8c4e2a834e6))

> - 앞서 조사한 entity 개념을 반영해서 DTO 패키지와 동일 레벨에 entity 패키지를 생성하였다. 일단 insert 쿼리로 인해 직접적으로 db 테이블과 매칭되는 reservationInfo와 reservationInfoPrice 만 이동시켰다.
> - entity와 dto 클래스들 사이에 명확한 네이밍 컨벤션이 있어야 할 것 같은데 추가로 조사가 필요하다.
> - dao 패키지에도 내부에 sql 패키지를 생성하여 sqls 클래스들을 분리하였다.





- PUT api/reservations/{reservationid} 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/b844d1b3298f58aaa5a1b9c629869cb4155a3010))

> - reservationId 값을 받아 cancelFlag 값만 수정하는 기능을 구현했다.
> - insert 때처럼 jdbc.core.simple 에서 update문도 쉽게 지원해주는 기능이 있는지 찾아보았지만 찾지 못했다. 그래서 jdbcTemplate의 update 함수를 사용했다.
> - 업데이트 적용 후 적용된 결과값을 ReservationParam 형태로 반환하는 함수를 POST 요청때 서비스에서 사용하던 로직에서 별도 함수로 분리하여 재사용했다. 





## [2020/11/26(목)]

### 수행 내역

- 예약하기 버튼 포워딩 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/4593721130f42ba2ad3ab0448119f3c8d83d3d00))

> - detailpage에서 예약하기 버튼을 클릭하면 eventHandler.js 파일에 추가한 헨들러가 reserve/{displayInfo} url로 요청
> - pageController에서 해당 url을 받아 reserve.jsp로 포워딩한다.
> - 포워딩하기 전에 requestScope에 미리 데이터를 바인딩할지, 클라이언트에서 api로 데이터를 요청할지 선택해야 했는데, 프론트에서 좀 더 동적인 구조를 구현해보고 싶어서 후자를 택했다.



- 프론트 reservepage 디렉토리 생성 및 구조화 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/1db14f4335a27b10fe60455bff2c2ca3c686c1e4))

> - 이번 요구사항에 최대한 객체호와 모듈을 사용해 개발하라는 항목이 있었기에 어떻게 프론트 구성을 짤지 고민을 많이했다.
>
> - 그래서 프론트에 **컴포넌트화**와 **mvc패턴** 을 적용시켜보기로 했다.
>
> - 화면이 각 뷰를 ES6의 class기능을 사용해 컴포넌트화했으며, 이 컴포넌트에 할당될 데이터와 이벤트를 관리할 컨트롤러를 만들었다. 최종적인 디렉토리 구조는 다음과 같다.
>
>   > ------ component : class로 만들어진 컴포넌트(view역할)들을 가지고 있는 디렉토리
>   >
>   > |--- controller : 컴포넌트의 이벤트와 데이터바인딩을 담당하는 전역 컨트롤러 클래스를 포함하는 디렉토리
>   >
>   > |--- reservepage.js : jsp에서 직접 로딩되는 js 스크립트 파일 



- GroupVisual 컴포넌트 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/d61ad124dc6c72ff657c918d15e92017b425b4f1))

> - 디렉토리 구조를 완성하고 첫 컴포넌트 클래스를 작성했다. 
> - 완성된 컴포넌트의 생명주기는 다음과 같다.
>   1. 호출부에서 new GroupVisual().getRenderedElement() 를 호출한다.
>   2. new 연산자로 인해 GroupVisual()의 constructor() 함수가 실행되고 DataController 로부터 데이터를 받아온다.
>   3. getRenderedElement() 함수가 실행되고 내부의 템플릿에 데이터를 바인딩한 뒤 완성된 element를 리턴한다.

 

- StoreDetail 컴포넌트 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/179b59419375732d74f76cbb180efe4916b89c0e))

> - 이전과 마찬가지로 컴포넌트 클래스를 만들고 dataController에 이 컴포넌트를 위한 데이터 전처리 함수를 구현했다.





## [2020/11/27(금)]

### 수행 내역

- BookingTicket 컴포넌트 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/a274b0866e5b61bd32c925eeb7b5cf8210ad9f8b))

- BookingForm 컴포넌트 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/d799ecab49a3565702f3624450bc1fb9b65edf9e))

- BookingTicket 이벤트 구현 ([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/c2418ef41a1d2536ebdb62746529bfc659029783), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/623e6db432d6c71a64640ed11c95f0a2c596b4db))

> - 컴포넌트화시킨 뷰들 사이에서 어떻게 이벤트를 핸들링할지 고민했다. 
> - 해당 컴포넌트 내부의 dom에만 접근하는 이벤트는 상관이 없지만, 다른 컴포넌트의 dom에 접근해야 하는 경우에는 상황이 많이 복잡해져 크게 3가지 구현방법을 고려했다.
>   1. 컴포넌트마다 자기꺼 자기가 갖고 document로 직접 접근(지역화) > 다른 컴포넌트의 dom에 접근하므로 의존성이 생긴다.
>   2. 이벤트핸들러용 전역 컨트롤러를 만듬(전역화) > 컴포넌트는 데이터를 바인딩해 dom element를 리턴하는 view 역할만 하게 된다.
>   3. 각 컴포넌트 내부만 건드리면 되면 자기가 가지고 있고, 다른 컴포넌트 돔 건드려야 하면 전역 컨트롤러에 구독형 함수에 등록(반반) > 조금... 이도저도 아닌 느낌이 들어서 채택하지 않았다. 다만 **구독형 함수패턴**은 매우 흥미로웠다.
> - 위의 3가지 후보중 2번째를 채택하여 적용시켰다. 컴포넌트는 철저히 view의 역할만 하고 컨트롤러에서 이벤트 역할을 담당하도록 분업을 하기 위한 것이 이유였다.



- 온라인 화상 코드리뷰

> - 프론트에 대한 전체적인 구조화에 대해 긍정적인 피드백을 받을 수 있었다. 자바스크립트 파일의 네이밍 컨벤션에 대해 지적받았는데 네이버의 네이밍 컨벤션 자료를 다시 한번 조사해봐야 할 것 같다.





## [2020/11/28(토)]

### 수행 내역

- ReservePage 뒤로가기 및 타이틀 정보 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/11274b22fc174e8ff3351f998d9f8c2a3b030073))

> - 뒤로갔을때의 페이지가 사용자가 이전까지 보던 상품의 detailpage여야 하기 때문에 history.back() 기능을 사용해 브라우저에서 뒤로가기를 클릭한 것과 동일한 동작을 하도록 만들었다.
> - 앞으론 페이지간의 사용자흐름을 고려해서 페이지 요청 url과 데이터를 받아오는 방식을 정해야할 것 같다.

- ReservePage BookingForm 유효성 검사 기능 추가 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/47b172ee5566ad86c56d545d5f225586f9b40c36))

> - 정규표현식을 사용해 유효성검사 기능을 만들었다.
> - 한글은 특이하게 ㄱ 같은 단음과 가 같은 자음+모음을 별도의 코드번호를 매겨서 **/가-힣/g ** 와 같이 처리를 해야했다. 
> - focus라는 이벤트를 활용했는데, 우선 유효성검사를 하는 타이밍은 각 input란에서 **focusout**되는 시점으로 하였다. 그리고, alert 메시지를 띄운 이후 다시 해당 input document에 focus()함수를 실행해 커서가 맞춰지도록 만들었다. **사용자 시나리오를 만드는데 있어서 좋은 기능**인 것 같다.

- ReservePage 약관동의 이벤트 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/6c70725cf9c270070fa687c1ac57e17e8dea1051))

> - 제공된 html 템플릿에 친절히 class를 add, remove하는 것으로 css가 적용되도록 만들어져 있었다. 덕분에 별도의 css 작업을 할 필요는 없었다.
> - **DOMElement.classList.toggle()** 기능을 사용해봤다. 제이쿼리를 사용하지 않는 순수 바닐라js에선 contains() 함수를 써서 일일이 클래스가 포함되어있는지 찾는것 보다 이 기능을 사용하는게 훨씬 효율적인것 같다.

- ReservePage 예약완료 기능 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/cca8e1943f062e7549ce8ee1e0658b1ff8b89977))

> - 필요한 자료를 입력한 뒤 예약하기 버튼을 클릭하면 예약이 되는 기능을 구현했다.
> - 앞선 ticket, form 작성에 대한 이벤트에 DataConroller.reservationParam 의 데이터에 접근하는 set 함수를 만들어놓았다. 덕분에 각 항목에 input값이 들어올 때마다 DataConroller.reservationParam의 지역변수가 하나씩 입력되고 최종적으로 예약하기 버튼을 누를때, 이 데이터가 param이 되어 post요청을 하도록 구현하였다.





## [2020/11/29(일)]

### 수행 내역

- BookingLoginPage 구현  ([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/16e9b3af231038ac407d4294d37bd7648c97bb64), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/811d905cbc58618a2814d994aecd99ce7da73255))

> - 상단의 예약확인 클릭시 BookingLoginPage로 포워딩 되도록 구현하였다.
> - 해당 페이지는 동적으로 보여줄 정보가 없기에 Component 구조가 아닌 단일 js파일로 이벤트만 핸들링하였다.
> - 이메일을 입력한 이후에는 MyReservationPage로 이동하며 url parameter에 login한 이메일값을 가진다.

- MyReservationPage 컴포넌트 구현 ([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/30bf58ed0a6d8a3325f63d3b7303d1efc35c9f5e), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/dcafed2f43c682dc38fadeb39cd2115a66ed85b6) ,[커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/64ed888f8f41d7b2064f02a6e90e5975a58ac5d5), [커밋링크4](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/144253f195ce44fb57263406578508b188cd0b1b), [커밋링크5](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/fa072c9fe9055f9785975a324b5b331318d10529))

> - 나의 예약현황을 조회하는 페이지를 구현하였다. ReservePage처럼 컴포넌트와 컨트롤러로 구성되어 있다. 
> - 컴포넌트 방식으로 구현할때, **컴포넌트의 단위**를 정하는 것이 꽤나 고민이었다. 화면의 어디서 어디까지를 하나의 컴포넌트로 묶을지 고민했는데, 이 페이지의 <article class="card_item"> 처럼 재사용성이 높은 뷰를 컴포넌트로 선정하였지만, 유사하지만 조금 다른 뷰의 경우 다른 컴포넌트로 둘지, 같은 컴포넌트에 파라미터를 주어서 변화를 줄지 선택해야 했다.

- MyReservationPage 예약 취소 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/e27809ce682f118ac0ecd59ff2b3667c6e6e8b09))

> - EventController를 사용해 put요청을 보내고 결과를 받아 dom을 조작했다.

- Session을 사용한 로그인 유지 구현 ([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/7118165521cc2d2097f34be34c5c90d3523f69b0))

> - 이전의 BookingLoginPage를 구현할때,  url 파라미터로 추가한 이메일을 백엔드의 pageController가 받아서 세션에 추가한다. 이후 상단바를 가지는 페이지들은 session에 이메일이 있는지 여부를 체크해 jstl문법으로 이메일이 있을경우 나의 예약정보와 링킹된 이메일버튼을, 이메일이 없으면 기존과 같이 로그인페이지로 넘어가는 예약확인 버튼을 노출한다.
> - 인터셉터에서는 preHandler를 통해 로그인여부를 콘솔에 로깅한다.




## [2020/11/30(월)]

### 수행 내역

- 로그 메시지 변경([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/fd62e5b4fdeba1d745aecb4af113fdd0ccfb1ed4), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/ef1ea36ded1f714f64250f54b55ad34cd4d6492d),[커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/82bdca4778fb42ceb95b406a9d78eb95e1689604))

> - 각 서비스 레이어에서 String.format으로 파라미터를 바인딩하고 Logger,error()로 출력하던 코드를 한줄로 병합하였다.
> - 사실 굳이 두 줄로 나눈것은 변수명을 할당해 의도가 보이는 코드로 만들어보고 싶었는데, 이런 코드에서는 큰 의미가 없는 것 같다.
> - 인터셉터의 메시지도 Logger를 사용하는 것으로 변경했다. 이전에 사용한 error이외에 info() 함수를 사용했는데, 각 함수(trace,info,degug,warn,error)가 메시지의 중요도를 의미하는 레벨 순서라는 것을 알게 되었다.



- 기능별 예외사항 처리([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/fe074e417745176bde050cca7455e2268868e685), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/9dfd70971c65e962f0bcc2a72e570c85f98e4b17), [커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/8ab0e419f1bc29792f31b0ddd31b02a3f55c81eb))

> - 테스트를 해보니 완성했다고 생각한 기능에서 여러가지 문제가 발생했다. 각 상황에 대해 예외처리를 해주었다.
> - 변경한 사항은 다음과 같다.
>   1. ReservePage에서 티켓을 선택하지 않고 제출했을 경우 경고창을 띄우는 예외처리 추가
>   2. MyReservationPage에서 예약취소를 수행했을때 상단의 Summary는 변경되지 않던 문제를 해결
>   3. 별도의 세션유지시간을 지정하지 않았던 부분에 세션을 10분으로 지정
> - 이런 문제들을 빠르게 해결하기 위해서 **유닛테스트**와 **로깅**이 중요한 것 같다. TDD까진 아니더라도 테스트를 간편화 하는 방법에 대해서 공부해봐야겠다.



- JS파일 및 디렉토리 네이밍 컨벤션 변경

> - 기존에 js파일들이 별도의 컨벤션이 없어 변경할 컨벤션을 조사하여 크게 2가지로 좁혀졌다. snake_case와 camelCase인데, 전자는 좀 옛날방식이라는 글을 많이 보기도 했고 아무래도 익숙한 camelCase를 채택했다.
>
> - 네이밍 컨벤션을 변경했더니 jsp에서 **js파일을 불러오지 못하는 오류**가 발생했다. git으로 초기화를 해도 해결이 안되서 혹시나 하는 마음에 연결된 톰캣 서버를 clean하였는데 해결이 됬다! 아무래도 디렉토리 이름같은 경우는 **서버를 실행시킬때 캐시값**으로 가지고 있는 것 같다.


