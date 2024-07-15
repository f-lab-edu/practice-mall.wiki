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


@MockBean : @Mock의 경우 단일 클래스와 해당 메서드에 초점을 맞춘 단위테스트 하는경우 @MockBean은 통합테스트에 주로 사용되면서  컨트롤러 단위 테스트에 사용


! 다른 어노테이션 추가 예정


@WebMvcTest : 

***

### 통합테스트 작성

전체 애플리케이션의 실제 동작을 확인하기 위해서는 통합 테스트
(데이터베이스, 웹 계층, 서비스 계층 등을 포함한 전체 애플리케이션의 동작을 테스트)

스프링 컨테이너를 띄워야하기 때문에 시간이 소요

스프링부트에서는 @SpringBootTest 어노테이션을 사용하여 통합 테스트를 작성한다. 


### Controller , Service Unit Test

controller : 컨트롤러는 들어오는 HTTP 요청을 처리하고 HTTP 응답을 보내는 역할을 주로하기 때문에 올바른 경로로 적절한 작업이 호출되는지 
작업이 올바른 보기나 응답 유형을 반환하는지 확인해야한다. 

service : 서비스는 애플리케이션의 핵심 비즈니스 로직을 구현하기에 기능 테스트 각 메서드에서 올바른 데이터를 반환하는지 확인한다. 또한 데이터가 잘 변경되는지 확인한다. 

[controller 유닛테스트시 사용해야하는 어노테이션]

@WebMvcTest : 스프링 MVC 계층 테스트를 위한 어노테이션으로, 컨트롤러 클래스만 로드하여 테스트하고 관련된 뷰나 데이터베이스와 같은 다른 빈들은 사용하지 않는다. 

@MockBean : 의존성으로 등록된 빈인 경우 Mock 객체로 대체해야 하는데, 여기서 @MockBean을 사용

특정 컨트롤러의 동작을 테스트하고, 관련된 빈들을 Mock 객체로 대체하여 테스트

(이렇게 스프링컨텍스트에 빈이 동록된 것을 사용하는 이유는 컨트롤러의 역할 때문이지 않을까싶음 -> 더 찾아볼 예정 )

[Service 유닛테스트시 사용해야하는 어노테이션]

@Mock : Mockito 라이브러리에서 제공하는 Mock 객체를 생성하기 위한 어노테이션 , 간단히 생성되고 원하는 메서드의 동작을 지정, 스프링컨텍스트와 관계없이 사용할 수 있는 장점이 있다. 

@InjectMocks : 위 설명과 동일 

* @Mock 와 @MockBean 차이점 한줄 정리  
@Mock 는 Mockito 라이브러리에서 제공하는 Mock 객체를 생성하기 위한 어노테이션이고 스프링 컨텍스트에 Mock 객체를 등록하는 어노테이션으로, 실제로 빈으로 등록되며 스프링에서 관리 

### Controller 
### Service 
@WebMvcTest, @SpringBootTest와 같은 테스트를 사용하면 Service만을 테스트하기가 어렵기 때문에 @ExtendWith(MockitoExtension.class) 활용해
Mockito 를 사용하게 된다.

- Service 내에 의존하고 있는 Mapper를 @Mock으로 선언하면 Mapper Bean에 의존하지 않고 테스트가 가능해진다.
- Service 를 @InjectMocks로 선언함으로써, @Mock으로 선언된 가짜 객체들을 의존한 Service 객체가 생성된다.


### Mockito
[verify - 검증]

[ArgumentMatchers]

Mock test를 진행하면서 필요한 객체를 mocking하고, 그 객체의 특정 메소드가 실행될 때, 어떤 값을 반환하는지 설정하는 경우

### Assertions


