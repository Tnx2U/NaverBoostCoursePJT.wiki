# 웹 앱 개발:예약서비스 2/4



## 객체지향 JavaScript

### 배열의 함수형 메소드

- Array.forEach(function(){}) : 배열의 각 원소에 대해 함수를 실행시킨다.
- Array.Map(function(){}) : 배열의 각 원소에 대해 함수를 실행시킨 뒤, 원본배열은 변형시키지 않고 함수결과를 각 원소로 가지는 새로운 배열을 리턴한다.
- Array.filter(function(){}) : 원본을 훼손하지 않고 배열의 각 원소에 조건문을 달아서 필터링한다.
- 위 함수들은 체이닝이 가능하다.
- Array.reduce() : 



### 객체 literal과 this

- this는 실행 타이밍에 결정된다.
- 자바스크립트의 객체는 기본적으로 singleton이다?



### this

- js에서는 함수나 전역 스크립트가 실행될때 실행컨텍스트를 가지는데, 그때 참조하는 객체가 존잰하며 this는 해당 실행 컨텍스트가 참조하는 객체를 의미한다.
- 상황별 this는 다음과 같다.
  1. 객체의 포함된 함수라면 해당 객체를 this 취급한다.
  2. 자신을 포함하는 객체가 없으면 전역객체를 this 취급한다.
  3. new를 통해 생성자로 만들어진 객체의 this는 자기자신을 가리킨다.
  4. 비동기로 함수의 인자함수에서는 undefined가 된다.
     - 화살표 함수로 할당하면 유지가 된다.
- 함수.call(객체) : 함수가 참조하는 객체를 파라미터로 넘겨준 뒤 함수를 실행시킨다.
  - 파라미터를 주는 방법만 다른 apply라는 함수도 있다.
- ES6에서 화살표함수 문법이 생기면서 또 상황마다 다르다.



### bind()

- call처럼 파라미터로 주어진 객체를 실행 컨텍스트 참조로 할당하게 해준다.
- 차이점은 bind는 함수를 실행시키지 않고 결과함수를 리턴하기만 한다.
  - 새로운 함수를 리턴한다는데 의의가 있다.
- 기본적으로 함수는 .을 찍으면 function객체로 변환된다.





## 라이브러리를 활용한 클린코드

### JQuery

- 자바스크립트 문법을 편하게 만들어주는 라이브러리
- 오래 해먹었다고 한다. 레거시가 많아서 국내에선 아직도 쓰인다고...
- 사용시 버전을 잘 확인해야 한다.
- 오버라이딩하지 않고 직접적으로 jQuery를 쓰는건 좋은 방법이 아니다.
- 대체 가능한 메서드는 표준을 쓰고 jquery 의존도를 줄이는게 좋다.



### HandleBar

- 개요 : 템플릿을 좀 더 편하게 만들어주는 라이브러리
- 기본적인 사용법은 다음과 같다

``` javascript
var template = document.querySelector("#listTemplate").innerText;
var bindTemplate = Handlebars.compile(template);  //bindTemplate은 메서드입니다.
var htmlResut = bindTemplate(data);
```

- 템플릿에 자체 문법을 통해 반복이나 조건을 명시할 수도 있다.

``` 
{{#if 변수명}} 
	{{#each 변수명}} 
		{{@index}} 
	{{/each}}
{{else}}
	<div>조건을 만족하지 못했네요</div>
{{/if}}
```

- help function : compile전에 해야한다?

``` javascript
Handlebars.registerHelper("likes", function (like) {
    if (like > 4) {
        return "<span>축하해요 좋아요가 " + like + "개 이상입니다!</span>";
    } else if (like < 1) {
        return "아직 아무도 좋아하지 않아요..";
    } else {
        return like + "개의 좋아요가 있네요";
    }
});

{{#likes like}}
	{{like}}
{{/likes}}
```

- es6의 Tagged template literals 공부


## 로깅

### SLF4j

- 자바에 있는 다양한 로깅 모듈들의 추상체, 일종의 로깅계의 레퍼런스 인터페이스 같은 느낌이다.
- logback이나 log4j, log4j2 와 같은 모듈들을 slf4j를 통한 브릿지 artifactId로 dependancy에 등록하면 추후에 로깅모듈을 변경했을때 별다른 conflict없이 사용이 가능해진다.
- SLF4j자체로도 기본적인 로깅기능이 있기때문에 여타 로깅모듈처럼 사용이 가능하다.



### Log4J2

- 점유율이 가장 높았던 log4j2의 후속모듈이면서 업데이트가 활발해서 이번에 채택한 로깅모듈이다.

- SLF4j와의 브릿지를 지원한다. 아래의 의존성만 변경해주면 SLF4J를 지원하는 다른 로깅모듈과의 변경이 손쉽게 가능하다.

  ```xml
  <dependency>
      <groupId>org.apache.logging.log4j</groupId>
      <artifactId>log4j-slf4j-impl</artifactId>
      <version>${적합한 버젼}</version>
  </dependency>
  ```

- log4j2는 system property > log4j2-test.xml > log4j2.xml 의 순서로 설정파일을 찾는데 이번에는 log4j2.xml을 생성해서 설정을 해줬다.

- 생성한 log4j2.xml 파일은 다음과 같다.

  ``` xml
  <?xml version="1.0" encoding="UTF-8"?>
  <Configuration status="INFO">
      <Appenders>
          <Console name="console" target="SYSTEM_OUT">
          	<PatternLayout pattern="[%-5level] %d{yyyy-MM-dd HH:mm:ss.SSS} [%t] %c{1} - %msg%n"/>
          </Console>
      </Appenders>
      <Loggers>
          <Root level="debug" additivity="false">
          	<AppenderRef ref="console"/>
          </Root>
      </Loggers>
  </Configuration>
  
  출처: https://engkimbs.tistory.com/861 [새로비]
  ```

- xml 파일에 사용된 각 태그의 기능은 다음과 같다.
  - Configuration : status 속성을 통해 해당 로그 레벨(로그의 동작)을 설정한다. INFO나 DEBUG를 쓰면 로그 내부를 더 상세히 조회하여 출력한다.
  - Appenders : 로그를 어떻게 출력할지 설정한다. 위에서는 콘솔로 출력하는데 파일에 저장하거나 디비에 저장하는것도 가능하다.
  - PatternLayout : 로그를 어떻게 남길지 패턴을 정한다. 이 문법에 대해서는 조금 더 공부해 봐야할 것 같다.
  - Loggers  : 각 로거에 대해 다양한 속성값으로 설정이 가능하다. logger는 다른 logger를 포함할수 있어서 해당 상황의 logger가 없다면 부모의 값을 디폴트로 설정한다.

