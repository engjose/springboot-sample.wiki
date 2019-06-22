### 如何写配置文件
在上一章节中我们已经知道SpringBoot采取约定大于配置的方式来进行开发, 这是一种很轻便的设计模式, 只要我们遵从springboot的规范, 它就能帮我们做很多的事情,但是有时候我们还需要进行业务配置参数, 并且还需要分环境配置, 接下来我们就讲讲如何配置自定义参数

### 编写自定义配置文件
SpringBoot提供了两种配置文件, 一种是基于properties的,我们都很熟悉, 一种是yaml/ yml 结尾的文件, 我个人比较推崇yaml/yml,所以接下来的配置中都采用yml格式. 

1.我们将刚才生成的项目application.properties 改名为application.yml, 注意这里springBoot约定, 必须为application-{环境} 开头这样的命名规范

2.在pom.xml中添加如下依赖, 这个依赖可加可不加, 主要是有的编译器不加会不提示

```xml
<!-- 配置文件提示 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-configuration-processor</artifactId>
    <optional>true</optional>
</dependency>
```
3.在application.yml中加如下配置:
```yaml
user:
  userName: TOM
  userAge: 23
```

4.创建配置类接收配置信息
```java
@Component
@ConfigurationProperties(prefix = "user")
public class UserConfig {

    private String userName;

    private String userAge;

	//...get and set
}
```
5.测试配置文件使用
```java
@RestController
@RequestMapping("/test")
public class TestController {

    @Autowired
    private UserConfig userConfig;

    @GetMapping("properties")
    public UserConfig getConfig() {
        return userConfig;
    }
}
```
这时候我们访问http://localhost:8080/test/properties 发现已经输出了配置信息
```json
{"userName":"TOM","userAge":"23"}
```


### 配置文件自定义, 非application开头
1.如果我们需要将业务配置分离开来, 配置到非application开头的环境配置文件中, 这时候我们可以自定义一个配置文件, 注意springboot这里自定义的只支持.properties结尾, 所以我们定义一个business.properties的文件:
```yaml
student.studentAge=22
student.studentName=TaoQi
```

2.创建一个配置类: @ConfigurationProperties 注解用来指定配置前缀, @PropertySource用来指定配置文件
```java
@Component
@ConfigurationProperties(prefix = "student")
@PropertySource("classpath:business.properties")
public class StudentConfig {

    private Integer studentAge;
    private String studentName;
	
	//... set and get 
}
```

3.测试使用:
```java
@Autowired
private StudentConfig studentConfig;

@GetMapping("properties")
public Map<String, Object> getConfig() {
    Map<String, Object> map = new HashMap<String, Object>();
    map.put("user", userConfig);
    map.put("student", studentConfig);
    return map;
}
```
访问: http://localhost:8080/test/properties
```json
{"student":{"studentAge":22,"studentName":"TaoQi"},"user":{"userName":"TOM","userAge":"23"}}
```

### 分环境配置文件
我们日常开发中, 相信大家有很多套环境配置, 比如测试环境的db 和产线 预发布环境的db配置是不一样, 那我们怎么办呢, 不要着急, springboot已经帮我们想好了, 只要我们按照springboot约定俗称的规范就行.

1.pringboot约定,我们不同环境的配置以application-{环境} 来区分, 这时候我们加不同配置文件 application-dev.yml 和application-qa.yml (dev:开发环境, qa:测试环境),分别配置:
```yaml
app-env: qa

app-env: dev
```

2.我们如何使用呢? 难道我们代码写两套注入, 一套dev,一套qa? 当然不是, springboot启动的时候可以用--传递参数或者使用-D传递

3.编写测试类
```java
    @Value("${app-env}")
    private String env;
    
    @GetMapping("/env")
    public String getEnv() {
        return env;
    }
```

4.使用参数启动项目, 首先编译打包: mvn clean package 先启动dev环境  java -Dspring.profiles.active=qa -jar springboot-sample-web-1.0-SNAPSHOT.jar ,访问测试:http://localhost:8080/test/env ---> dev 同样测试qa环境 打印qa, 至此我们的环境隔离已经测试完毕
