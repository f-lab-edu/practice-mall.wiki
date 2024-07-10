Unit test
단위테스트, 단위테스트란 구성 요소 또는 모듈 테스트는 예상되는 동작을 검증하기 위해 격리된 소스 코드를 테스트하는 소프트웨어 테스트의 한 형태이다. 

[출처](https://en.wikipedia.org/wiki/Unit_testing)

* 단위테스트의 목적
 1. 코드의 정확성을 확인한다.
 2. 모든 기능과 절차를 테스트한다. 
 3. 개발 주기 초기에 버그를 수정하고 비용을 절감

* 단위테스트의 유형

수동테스트와 자동화테스트가 있다.

* 단위테스트 3가지 기법

Black Box Testing,White Box Testing,Gray Box Testing (정리필요)




* 유닛테스트? 통합테스트?
 1. 유닛 테스트는 작은 단위의 코드, 주로 비즈니스 로직을 테스트하는 데 사용 반면, 통합 테스트는 애플리케이션의 여러 구성 요소가 함께 동작하는지를 확인하는 데 사용
 2. 유닛 테스트는 빠르게 실행되며, 코드의 작은 부분을 집중적으로 테스트, 통합 테스트는 전체 애플리케이션의 동작을 확인하기 때문에 실행 시간이 길어질 수 있음


# Spring Boot 에서 테스트 

스프링 부트는 이러한 테스트를 쉽게 작성할 수 있는 다양한 도구와 어노테이션을 제공

@SpringBootTest :통합 테스트를 쉽게 작성할 수 있게 해줌, 단위테스트(유닛테스트)와 분리해야한다. 

### 유닛테스트 작성
1. 코드의 작은 단위를 테스트하는 데 사용
2. 주로 비즈니스 로직을 테스트
3. 외부 의존성을 최소화하는 것이 중요

JUnit(자바에서 사용하는 테스트프레임워크)과 mock objects 사용해 코드를 격리하여 테스트할 수 있다. (외부 의존성을 모킹하여 테스트할 수 있음)

[mock objects]

Mockito라이브러리 (외부의존성을 모킹하여 테스트할 수 있게 함)를 통해 빈을 동적모의로 구성

즉, Mockito를 사용해 mapper 나 repository를 모킹하고 Junit 를 사용해 결과를 검증한다. 

이는 DB의 접근을 최소화할 수 있다. 

[유닛테스트 지원 클래스] 
org.springframework.test.util

org.springframework.test.web


[ Mockito 라이브러리의 주석 ]

@Mock : 모의 객체 생성 


@InjectMocks : 테스트된 객체에 모의 필드를 자동으로 주입

@RunWith(MockitoJUnitRunner.class) :Mock 객체를 사용하기 위한 어노테이션으로 JUnit4에서 사용 

@ExtendWith(MockitoExtension.class):Mock 객체를 사용하기 위한 어노테이션으로 JUnit5에서 사용 


@MockBean


! 다른 어노테이션 추가 예정


@WebMvcTest : 

***

### 통합테스트 작성

전체 애플리케이션의 실제 동작을 확인하기 위해서는 통합 테스트
(데이터베이스, 웹 계층, 서비스 계층 등을 포함한 전체 애플리케이션의 동작을 테스트)

스프링 컨테이너를 띄워야하기 때문에 시간이 소요

스프링부트에서는 @SpringBootTest 어노테이션을 사용하여 통합 테스트를 작성한다. 


### Controller , Service Unit Test


@WebMvcTest : REST 컨트롤러를 사용한 단위 테스트