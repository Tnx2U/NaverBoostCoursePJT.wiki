## [2020/12/01(화)]

### 수행 내역

- PJT5 클로징 및 PJT6 브랜치 생성



- PJT6 강의시청 및 요약([위키링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/wikis/lecture06))

> - 모든 강의 수강



- PJT6 명세서 확인



- SLF4J 문법을 사용해 로깅포맷 변경([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/7e051520bc47c554814cf69c1c5cc2ba20769c08))

> - 강의에서 배운 SLF4J의 {} 문법을 사용해서 기존의 log4j2로 작성한 로깅코드를 수정





## [2020/12/02(수)]

### 수행 내역

- 프론트가 요청한 이미지를 백엔드에서 다운받아 제공하도록 기존 서비스 변경([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/fe605c51157b115ca161d9c1567ef58485261de6), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/6ea0574d9cdeb9e09b5b613b75fbbff9d189c5b9))

> - 기존에는 프론트의 img 태그에서 src 속성으로 바로 서버의 파일에 접근했었다. 하지만 이번 강의를 통해 배운 파일 다운로드기술로 api 요청을 받으면 해당 파일을 다운로드받아 반환하는 conroller를 만들게 되었다.
> - ImageService와 ImageController 클래스를 생성하였다. ImageController의 경우 Body값에 이미지를 byte 형태로 넣어주기 위해 **@ResponseBody** 어노테이션과 byte[]타입의 리턴값을 가지게 했다. 하지만 @ResponseBody가 없어도 정상적으로 작동해 조사를 해보니, **@RestController** 어노테이션을 사용하면 @ResponseBody와 @Controller 어노테이션을 동시에 적용시키는 효과를 가지게 되어서 따로 달 필요가  없었다.
> - 리턴타입인 byte[]의 형태로 만들기 위해서 강의에서는 직접 buffer에 카운트하는 방식을 썻지만 파일스트림을 byte[]로 만들어주는 IOUtils 라이브러리를 사용하여 가독성을 높였다.
> - 서비스 레이어에서 FileInputException와 IOException라는 2가지 예외처리를 catch로 처리했는데, 한 catch문에 | 문법으로 합쳐지지 않아서 조사했더니 둘은 부모자식관례라서 같은 catch문에서 사용이 불가능했다. IOException하나만 사용하면 되기 때문에 코드를 수정했다.



- 명세서의 api/reservation/{reservationInfoId}/comments 컨트롤러, 서비스 생성([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/6cafe9fe0f0f69851e7650b81ddeea82007c4d37))

> - 요구사항 명세서의 코멘트를 DB에 등록하기 위해 ReservationController와 CommentService에 postComment() 함수 생성
> - 세부적인 로직은 구현하지 않았다. post api 요청시 데이터를 입력받는 함수는 처음 작성해보기에, 프론트에서 어떤 구조로 보냈을때, 백엔드에서 어떤 라이브러리로 어떻게 받아야 할지 감이 잘 잡히지 않았다.그래서 ,우선 프론트를 먼저 만들어 요청을 날려보고 요청 패킷을 확인하여 그에 맞게 백엔드를 만들기로 했다.



- reviewWrite 페이지 구조 생성 및 myRservation 페이지와 연결([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/37ed586a8f57980d6338442061290b5ea95f652f))

> - 한줄평을 작성하는 페이지를 이전과 마찬가지로 컴포넌트구조로 작성하였다. 이번엔 특히 상단 별점부분을 컴포넌트로 작성하라는 요구사항이 있어서 더욱 컴포넌트 구조화에 고민을 할 예정이다.



## [2020/12/03(목)]

### 수행 내역

- reviewWrite 페이지에서 공연타이틀 정보 출력하도록 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/eba45d4bf0f3b9e0422e9613e7f49fa79914ebb9))

> - title정보는 한번 출력하고 이후에 사용되지 않기 때문에, 이전 페이지에서 URL에 queryString으로 보낸 다음에 백엔드의 controller에서 requestScope에 저장하여 jsp에서 출력하는 방식을 채택했다.



- reviewWrite 컴포넌트 구현([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5fc5e59cbf2d60ef08f85f44135f1e79dfa4f788), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/623561e3b16f365e2c3fd1a566d812f6e2eb53b5))

> - reviewWrite 페이지의 컴포넌트를 구현했다. 
> - 이전 페이지의 컴포넌트는 각페이지의 메인 js파일에서만 컴포넌트를 불러오는 1단계 구조였지만, react나 Angular 같은 컴포넌트 기반 프론트 프레임워크(or라이브러리)를 보며 **컴포넌트를 다단계로 사용**해보고 싶었다.
> - 이번엔 reivewWirteForm이라는 컴포넌트를 하나 만들고 해당 컴포넌트 안에서 ReviewContent, ReviewFooter, ReviewScore, ReviewSubmit이라는 4개의 컴포넌트를 **자식 컴포넌트** 로 가지도록 만들었다.
> - 이렇게 컴포넌트를 부모자식 구조로 만들어보니 부모와 자식의 컴포넌트가 같은 레벨의 디렉토리에 있는게 이질감이 느껴졌다. 조금 공부를 해보니 최근 React같은 라이브러리에서는 **Atomic Design**이라는 디렉토리 구조로 구분을 한다고 해서 추후 적용해볼 예정이다.



- EventController에 reviewWrite 이벤트 구현([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/764f497dde541cc90ef3907f9898cec4dcf3bbd7), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/c03cad835b49640a2ae33de2fd07ff9893972d3c), [커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/912eda921cab02529679e5cc1d27d97ab13636ea))

> - 이전과 마찬가지로 컴포넌트가 view를 담당하고 EventController가 전역으로 컴포넌트간의 이벤트를 핸들링하도록 구현했다.
> - 구현한 이벤트는 다음과 같다.
>   1. 스코어 이벤트
>   2. 코멘트 작성 이벤트
>   3. 이미지 업로드 및 썸네일 이벤트
> - 스코어 이벤트의 경우 일전에 배운 eventDeligation을 사용해 input들을 감싸는 상위 태그를 클릭해도 어떤 태그가 선택됬는지 판단하여 그 하위의 css값을 수정하도록 만들었다.
> - 코멘트 작성 이벤트는 'click', 'focustout', 'input' 등 다양한 이벤트를 사용했다. 'input' 이벤트는 이번에 처음 사용해봤는데, 본래 글자가 타이핑될때마다 하단의 현재 글자수를 실시간으로 업데이트 하기 위해 'change' 이벤트를 사용했었다. 하지만 textArea 태그는 change이벤트가 타이핑을 끝내고 focusout이 되면 적용이 되어서 값이 하나하나 들어올때마다 event가 발생하는 'input'을 사용하게 되었다.
> - 이미지 업로드 및 썸네일 이벤트는 강의에서 사용된 로직을 거의 그대로 적용시켰다. 





## [2020/12/04(금)]

### 수행 내역

- api/reservations/{reservationInfoId}/comments 구현([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/7b133838c9e2c347b77f9e29849459ac28885723), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/bbbaac468261b28586ece0d24922ee753de1ad96), [커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5c47618c57d554a0723c148306994d707e10a96d))

> - 작성된 코멘트를 submit하여 DB에 저장하는 일련의 로직을 구현했다.
> - 강의에서 추천받았던 **formData** 객체를 사용해서 전송하는 방법을 채택했다. score, productId, comment 정보의 경우 별도의 input태그로 감싸져있지 않아서 formData에 append시켜 최종적으로 formData 하나만 전송하게 되었다.(reservationInfoId는 URL경로에 있어서 미포함)
> - multipart post를 전송하는 handlePostAjaxMultipart() 함수를 jquery로 작성하여 share/ajaxHandler.js에 추가했다. 바닐라js의 숙련도를 위해 가능하면 jquery를 지양할 생각이었는데, ajax요청의 상세한 설정값 하나하나를 지정하기엔 정말 편하고 가독성의 차이가 심해서 적용해보았다. 
> - spring의 controller에서 분명 hander가 함수가 실행됬다는 info 로그는 남긴는데 함수진입이 안되어 한참을 헤매었다. 알고보니 MultipartFile 의 name이 다른 문제였는데 url 전송시 data의 네이밍체크는 정말 중요한거 같다.(이런게 귀찮아서 object맵핑을 하는거 같기도 하고...)
> - 사진이 포함되어 있을 경우 총 3개의 테이블에 insert를 사용해야 해서 각각에 맞는 entity 클래스를 생성하고 simpleInsert를 사용했다. 별도의 쿼리문이 필요없다는건 정말 큰 장점이다.
> - 이미지파일을 저장하기 위해 강의에서 사용한 버퍼와 스트림방식 저장코드를 썼는데 분명 좀 더 간편하게 만들어주는 라이브러리가 있을 것 같다.



- 기타 기능 테스트([커밋링크1](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/dd262278eae866f310e974df6d8243074c0a09f0), [커밋링크2](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/74093d4e35232b41b20bf062e59107d7f8ef4006), [커밋링크3](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/c4c05616a9f56b3135727d15822e3977041d2381))

> - 기본기능이 완성되어 기능 테스트를 하며 몇가지 문제점을 찾았다.
>   - 저장되는 이미지 파일에 현재시각을 밀리세컨 단위로 넣어 유일성을 강화했다.
>   - css에 일부 이미지가 경로를 찾지 못하는 문제를 수정했다.
>   - 리뷰 완료후 나의 예약 페이지로 넘어가지 않던 문제를 history.back() => location.href로 수정했다.
> - hitory.back() 기능을 너무 남발하고 있지 않나라는 생각이 들었다. 구체적으로 언제 사용하는게 적절한지 공부해야겠다.
> - QA의 중요성을 느꼈다. 수정하고 테스트하면 뭔가 새로운 예외문제가 끝도 없이 나온다....



## [2020/12/05(토)]

### 수행 내역

- api/reservations/{reservationInfoId}/comments 예외처리 추가([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/ac21d70c0dc27bccb4edefa1686ba57b69526598))

> - 어제에 이어서 몇가지 예외처리를 더 추가했다.
> - 이미지파일이 포함되지 않을 경우에 대한 예외처리를 구현했다. MultipartFile을 삭제한 함수를 하나 더 만들어 봤는데, url path를 지정받는 컨트롤러는 자바의 다형성이 적용되지 않는 듯했다. MultipartFile의 required를 false로 하고 그에 맞는 서비스 함수를 추가 구현해서 해결했다.
> - score값을 지정하지 않으면 자동으로 0이 들어가도록 구현했다.





## [2020/12/07(월)]

### 수행 내역

- 한줄평을 400자 이상 입력이 안되도록 예외처리([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5d84cb5fbd29dafc53878eed5a780aff86df416f))

> - 기존에는 400자 이상 입력한 뒤 focusout을 통해 알림 메시지만 송출했지만, 이번에는 input 이벤트를 통해 타이핑을 할때마다 로직을 수행하여 400자 이상은 아예 입력이 되지 않도록 구현했다.
> - 사용자 시나리오상 이 방법이 더 좋은 것 같다.



- 한줄평 이미지 여부에 따른 분기로직 service레이어로 이동([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/d4d929b77f96d35ab955f4f8ac604ce470e935f9))

> - 본래 이미지 여부에 따른 로직 분기를 컨트롤러에서 하고 있었다. 하지만 비즈니스 로직은 모두 서비슬 레이어에서 담당하는 것이 역할에 충실할 것 같아 서비스 레이어로 이동하였다.



## [2020/12/08(화)]

### 수행 내역

- 이미지 업로드, 다운로드 로직 try-with-resource로 변경([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5ea60c42afa739e2dc220c3baf38d6903ebb1f1a))

> - pjt2에서 배운 try-with-resource방식을 사용해 close()를 해줘야하는 함수들을 묶어서 코드의 길이를 간소화시켰다.



- 로그아웃 기능 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/b73b90cec9906a071ed1b5c47aa0ea3c918986df))

> - 명세서엔 없지만 로그아웃 기능의 필요성을 느꼈다.
> - removeSession(AttributeName) 함수를 사용하니 간단하게 삭제되었다. 유지기간을 통해 간접적으로 삭제하는 쿠키와는 다르게 session은 명시적으로 삭제가 가능해서 좋은 것 같다.



- api/reservation/{reservationInfoId}/comments 파라미터 모델화 시도([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/f706ed477bb1258949c118ba07d5a62edd970d0d))

> - 멘토님의 피드백을 받고, 해당 api에서 요구하는 파라미터가 너무 많은 것 같아 CommentRequest라는 dto를 구현하고 이 모델을 통해 가져오도록 구현했다.
> - 하지만 이 방식을 사용하면 이미지가 null 값을 경우 라우팅이 정상적으로 작동하지 않는 문제가 발생했다.
> - 이 문제를 해결하기 위해 json serialize방식을 추천받았는데, 이번 요구사항에 formData사용을 추천해서 사용했는데 json serialize방식을 쓰면 프론트에서 json형태로 송신해야 하기에 formData기술을 포기해야 했다. 
> - 대체재로 @Valid 어노테이션 사용에 대해 알아보고 적용시켜보았다. dto 내부에서 지역변수에 @NotNull과 같이 해당 속성값의 특성을 지정하는 방식이었는데, 아쉽게도 마감 전까지 적용하기엔 조금 벅찼다. 추후에 공부해보고 적용시켜 봐야겠다.