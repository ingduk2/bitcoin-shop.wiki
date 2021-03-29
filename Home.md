Welcome to the bitcoin-shop wiki!
* **[개발 관련 문서]**
  * [규칙](https://github.com/ingduk2/bitcoin-shop/wiki/%EA%B7%9C%EC%B9%99)
  * [설계](https://github.com/ingduk2/bitcoin-shop/wiki/%EC%84%A4%EA%B3%84)

* **[이슈]**
  * 테스트코드에서 jpa n+1 발생시키려고 했는데 안되서보니 영속성컨텍스트때문에 발생안한듯.. entityManaber.clear 로 초기화해줘야 발생.
  * Dto getter 있어야 변환됨
  * springRestDoc boolean, String 은 익셉션 발생. https://lannstark.tistory.com/10
  * webtestclient security 적용이 안되서.. 포기. https://github.com/HomoEfficio/dev-tips/blob/master/Spring-Boot-WebFluxTest-%EC%A3%BC%EC%9D%98%EC%82%AC%ED%95%AD.md
  * @Before
    public void setup() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(webApplicationContext)
                .apply(springSecurity()).build();
    } 이유??
  * Spring Security의 기본 CSRF 설정에서는 GET, HEAD, TRACE, OPTIONS 메소드 요청에 대해서는 CSRF를 면제(allow)해서 POST에서만 403이 적용됩니다.
    더 정확히는 @SpringBootApplication 애노테이션이 @EnableAutoConfiguration을 포함하여 적용하기 떄문입니다.
    CSRF에 대해서는 자세히 얘기하는 것을 다음으로 미루겠습니다만, 백엔드가 View(JSP 등)을 직접 핸들링 하던 시절의 보안 수단중 하나입니다.
  * @EnableSecurity 없어도 되는것같은데..
  

* **[일지]**
  * [2021-03-27](https://github.com/ingduk2/bitcoin-shop/wiki/2021-03-27)