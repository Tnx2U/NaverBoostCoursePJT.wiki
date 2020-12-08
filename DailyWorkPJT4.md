## [2020/11/18]

### 수행 내역

- 프로모션 회전 이벤트 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/862d9181810c25a4287b38f0a31c407c61b7d3c6))

> - https://im-developer.tistory.com/97 게시글을 참고하여 구현. 
> - 본래 요구사항에서는 이미지가 2개를 초과하더라도 2개까지만 표현하면 되기에, 그에 적합한 코드를 짤수 있으나 확장성을 위해 2개 초과에 대해서도 적용 가능한 코드 작성
> - 슬라이드 리스트의 가장 앞과 , 가장 뒤에 각각 가장 뒤와 가장 앞의 슬라이드를 덧붙이고 해당 방향으로 이동시 실제 그 슬라이드가 있는 위치로 **transform: translate3d()** 값을 수정하는 원리이다.
> - 맨 뒤나, 앞으로 이동시 잠깐 transition 속성을 끄고 이동하는 트릭이 존재한다.

- api/products/{displayInfoId} 요청의 로직을 컨트롤러에서 서비스 레이어로 이동([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5b3d220116324160d72f9249710d10eda86cbc07))

> - 컨트롤러에는 비즈니스로직이 없는것이 맞다고 판단되어 로직을 서비스 레이어로 이동
> - 요구하는 데이터들을 모두 담기 위해서 displayInfoResponse라는 DTO를 구현
> - productService에서 해당 로직을 담당하고 **서비스에서 다른 서비스를 사용하기도 한다 **는 것을 확인해서 averageScore 값은 commentService에서 구현하고 해당 함수를 productService가 사용하도록 구현했다.
> - 컨트롤러가 상당히 깨끗해져서 컨트롤러 영역, 서비스영역, dao영역의 역할이 좀 더 명확해졌다.

- 한줄평 더보기 페이지 구현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/3cbff64979308119b0c22047c01feaff68003b68))

> - 한줄평 더보기 클릭시 이동하는 페이지와 데이터 바인딩을 구현
> - 이 기능에 관해서는 요구사항 명세서에서 별도의 언급이 없으므로 컨트롤러에서 데이터를 전처리하고 requestScope에 저장한 뒤 포워딩 하는 방식으로 구현했다. > 이 방법이 최종렌더까지 속도가 좀 더 빠른것 같다.
> - api/products/{displayInfoId} 에서 사용하던 averageScore기능이 중복으로 필요해서 commenService에 getAverageScore() 함수를 구현해 사용할 수 있도록 만들었다.



### 작업 예정

- JS코드 분리
- log4j 조사





## [2020/11/19]

### 수행 내역

- JS코드 분리([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/be0bff916cd085a87df51650e17f5cdd61f4b155))

> - detailpage.js의 파일을 분리했다.
> - 이전 mainpage.js를 분리할때는 단순히 여러 js파일로 쪼갠 뒤 jsp에서 읽어오도록 만들었지만 이번에는 **ES6의 모듈 기능을 사용해서 분리했다.**
> - import 와 export를 사용해서 객체, 함수를 내보내고 가져올수 있게 만들었는데 다음과 같은 장점이 있다
>   1. 모든 스크립트를 일괄로 읽어오지 않고 필요할 때, 필요한 모듈만 불러오므로 리소스를 아낄 수 있다.
>   2. html, jsp파일에서 연결해줄 js파일이 대폭 줄어든다.(실제로 초기화 함수만 있는 detailpage.js 하나만 불러온다.)
>   3. ide의 기능을 활요해 사용하는 함수를 ctrl+클릭하면 해당 함수가 구현된 부분으로 넘어가서 로직의 흐름을 알아보기 매우 편하다. 단순히 스크립트를 여러 파일로 쪼개면 이 기능이 동작하지 않는다. 협업할때 매우 유용할 것 같다.
> - 이 기능을 사용해서 **프론트앤드의 전체 디렉토리 구조**를 만들었다. 디렉토리 구조는 다음과 같다.
>   1. 페이지별로 디렉토리를 나누고 해당 디렉토리(==페이지 이름)이름과 동일한 스크립트 파일 1개를 만든다.
>   2. 해당 파일에서 import 기능으로 필요한 기능을 다른 스크립트에서 불러온다.
>   3. 해당 디렉토리에서는 해당 페이지에서만 사용되는 렌더함수와 이벤트 함수를 각각 eventhandler.js, renderer.js로 가지고 export로 함수를 제공한다.
>   4. 페이지별로 공용으로 사용되는 기능share 디렉토리에 모아서 사용한다. ex) ajaxhandler.js, util.js

- 코드 리뷰

> - 온오프라인 코드리뷰를 통해 피드백을 받았다.
> - 리뷰내용은 [오프라인 코드리뷰](https://wiki.navercorp.com/pages/viewpage.action?pageId=529311133) 에 등록.
> - 코드를 짜며 고민했던 흔적들을 문서화할 필요성을 느껴서, 문서작성에 좀 더 시간을 투자하기로 했다.


### 작업 예정

- log4j 적용





## [2020/11/19]

### 수행 내역

- log4j2 적용([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/5c281eab4d5ffa026523dc0131d86108e164040c))

> - 로깅모듈에 대해 공부하면서 SLF4J라는 로깅 모듈의 추상체에 대해 공부하게 되었다.
>
> - 해당 모듈과의 브릿지를 제공하는 모듈을 후보로 조사하여 업데이트가 가장 활발하고 정보도 많은 log4j2를 채택하게 되었다.
>
> - 각 서비스 객체의 트랜젝션 함수별로 try-catch를 통해 예외처리를 해주고 catch구문에 log4j2의 LOGGER객체를 사용했다. 출력한 메시지는 사전에 log4j2.xml로 설정한 포맷에 버그를 추적할수 있도록 인자값을 포함한 커스텀 메시지를 합쳐주었다.
>
> - 최종적인 메시지의 구조는 다음과 같다
>
>   <code> log4j2 포맷(시간, 발생위치) + 커스텀 메시지(인자) + Exception객체.getLocalizedMessage() </code>
>
> - dao객체에서 예외처리는 트랜젝션이 아니므로 별도로 설정하지 안았고, 컨트롤러는 최대한 깔끔해야한다는 개발가이드에 따라 최종적으로 서비스 레이어에만 예외처리 메시지를 두었다.
>
> - log4j2에 대해 공부한 내용은 위키에 등록했다. [링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/wikis/lecture04)



- JSTL의 numberFormatter 사용해서 score 표현([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/e314b76cf1b8e4640ed8fa377fcda742869f4da9))

> - 어제 코드리뷰를 통해 멘토님이 소개해주신 JSTL의 numberFormmater를 사용해 보았다.
>
> - 기존에 한줄평의 점수를 0.0처럼 표현하기 위해서 score값 뒤에 .0을 붙이는 방법을 임시로 사용했었다.
>
>   ```
>   <%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>
>   ```
>
> - 위의 jstl fmt 라이브러리를 사용하면 사용자가 직접 출력포맷을 설정할 수 있다. 실제 사용부는 다음과 같다.
>
>   ```
>   <fmt:formatNumber value="${comment.score}" type="pattern" pattern="0.0" />
>   ```



- commentService의 함수 재사용([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/7ab876738d43ff0b181e4cfab053c19c7ef0abb7))

> - 기존에 ProductService의 getDisplayInfoResponseByDisplayInfoId() 에서 CommentDao에 직접 접근하여 수행하던 로직을 commentService의 getCommentsByDisplayInfoId() 함수를 재사용 하는 것으로 대처
> - 서비스에서 다른 서비스의 기능을 사용하는 것이 MVC패턴을 해치지 않으면서도 경우에 따라 효율적이어서 변경하였다. 
> - 실제로 productService의 코드가 5줄 정도 줄어들었다.
> - 이런 상황도 감안하면서 앞으로 dao와 service를 작성해야 할 것 같다.



- reservationController의 상수 review.jsp파일로 이동([커밋링크](https://gitlab.edwith.org/nts-2020-2nd-team3/cho_hyun_wook/commit/682dc6f404640a44b12741768247fdb3c7b9f55f))

> - 코드리뷰를 하며 컨트롤러 상수가 선언되는 것을 피하라는 피드백을 받았다.
> - 이전처럼 requestParameter에 default값으로 넣기도 애매하여 아예 포워딩할 jsp 파일에서 java문법을 사용해 내부 지역변수로 선언해 사용하였다.
> - 적절한 방법인지 확신이 들지 않아 멘토님께 한번 더 여쭤봐야 할 것 같다.



- 문서정리

> - 위키를 정리했다.
> - 코드리뷰에 대한 키워드 공부와 별도로 혼자 공부한 문서들의 경계가 모호하여 프로젝트별 학습문서에 통합하였다.
> - 최종적으로 위키에는 다음과 같은 2종류의 문서만 남겨둘 예정이다.
>   1. 프로젝트에 대해 학습한 모든 내용(강의 ,피드백 키워드 공부, 기타) : 프로젝트별 학습 문서
>   2. 매일 프로젝트를 구현하여 작성한 공부, 구현하며 했던 생각들, 결과 : 일일 일지


- PJT4 클로징 태그(예정)


### 작업 예정

- PJT5 강의 학습
- PJT5 프로젝트 명세서 미리보기