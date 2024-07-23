! 프로젝트를 진행하면서 학습한 부분을 기록해두기
### @RequiredArgsConstructor 

@RequiredArgsConstructor는 초기화 되지않은 final 필드나, @NonNull 이 붙은 필드를 파라미터로 받는 생성자를 생성해 줍니다.
새로운 필드를 추가할 때 다시 생성자를 만들어서 관리해야하는 번거로움을 없애준다. (@Autowired를 사용하지 않고 의존성 주입)

###### @RequiredArgsConstructor 사용시

    @RestController 
    @RequiredArgsConstructor
    @RequestMapping("/product")
    public class ProductController {

    private final ProductService productService;

###### @RequiredArgsConstructor 사용하지 않고 생성자 주입코드 사용시 

    @RestController 
    @RequestMapping("/product")
    public class ProductController {

    private final ProductService productService;
    @Autowired 
    public ProductController(ProductService productService){
         this.productService = productService; 
    }

***

### @AllArgsConstructor / @NoArgsConstructor

두 어노테이션은 생성자를 자동 생성해주는 어노테이션으로 

* @NoArgsConstructor : 파라미터가 없는 디폴드 생성자를 생성

  * 클래스에 명시적으로 선언된 생성자가 없어도 인스턴스를 생성할 수 있음
* @AllArgsConstructor : 모든 필드 값을 파라미터로 받는 생성자 생성

  * 클래스의 모든 필드를 한 번에 초기화 할 수 있음

(위의 @RequiredArgsConstructor도 자동으로 생성자를 만들어주는 어노테이션 중 하나)

***

### @Controller 가 아닌 @RestController 사용이유


### @WebMvcTest
 