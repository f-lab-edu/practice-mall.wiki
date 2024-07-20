! 프로젝트를 진행하면서 학습한 부분을 기록해두기
### @RequiredArgsConstructor 

@RequiredArgsConstructor는 초기화 되지않은 final 필드나, @NonNull 이 붙은 필드에 대해 생성자를 생성해 줍니다.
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

### @AllArgsConstructor

***

### @Controller 가 아닌 @RestController 사용이유
 