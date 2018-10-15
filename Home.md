# _Swagger_-ui with a Spring boot API
1. Adding the Maven Dependency
```
<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger2</artifactId>
    <version>2.9.2</version>
</dependency>

<dependency>
    <groupId>io.springfox</groupId>
    <artifactId>springfox-swagger-ui</artifactId>
    <version>2.9.2</version>
</dependency>
```
2. Configuration of your project
* create a class java in your project with annotation @Configuration
* Swagger 2 is enabled through the @EnableSwagger2 annotation
like this 
```
@EnableSwagger2
@Configuration
public class SwaggerConfig {

            @Bean
	    public Docket api() { 
	        return new Docket(DocumentationType.SWAGGER_2)  
	          .select()                                  
	          .apis(RequestHandlerSelectors.basePackage("com.example.jooq.web"))              
	          .paths(PathSelectors.any())                          
	          .build();                                           
	    }
}
```
'com.example.jooq.web' is the package of your controller
3. Swagger-ui in your browser by visiting http://localhost:8088/swagger-ui.html

![swagger-uihtml](https://user-images.githubusercontent.com/42948484/46962808-f98bd800-d09b-11e8-93ff-b076366c3a95.PNG)

4. Goto your Controller :

```
@RestController
public class ServicesApp {
	@GetMapping("/testHero")
	public String testRest() {
		return "jawadiTest";
	}
}
```
![2](https://user-images.githubusercontent.com/42948484/46962972-67380400-d09c-11e8-9a82-245296a6db0b.PNG)

5. yo, my response :)

![3](https://user-images.githubusercontent.com/42948484/46963143-cbf35e80-d09c-11e8-9012-f09e99f7d00c.PNG)










