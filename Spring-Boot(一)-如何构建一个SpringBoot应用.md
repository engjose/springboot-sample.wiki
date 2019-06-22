### 为什么SpringBoot
在没有SpringBoot的时候我们搭建一个Spring Web项目需要配置很多繁琐的xml配置文件, 还需要自己去整合各种jar包依赖, 甚至有时候还会出现各种配置问题,让我们摸不着头脑. 是不是你也有相同的感触, 如果有那就一起打开胸怀拥抱SpringBoot吧

### SpringBoot解决了什么问题
SpringBoot的出现主要简化了Spring复杂的开发流程, 内置Tomcat容器, 加入健康检查, 管理监控平台, 开箱即用, 等等等等.... 简单一句话就是 "一行代码的事为什么要写500行".

### 环境说明
>1.开发工具:IDEA
>2.JDK:java8
>3.构建工具:Maven3
>4.SpringBoot版本:2.1.5.RELEASE

### 创建一个SpringBoot项目
>1.Idea选择File ---> New Project ---> Maven
>2.选择Maven项目
>3.Group: com.kona
>4.ArtifactId: springboot-sample
>5.Version:1.0-SNAPSHOT

1.我们创建好第一个springboot-sample项目之后, 为了能更贴近企业的项目架构我们会一步步演进, 至此请删除src/下的所有目录和文件, 只保留pom. 我们将这个工程作为父项目

2.配置父项目的pom.xml文件, 这里引入了kano-dependencies, 这个工程使我们所有项目的父项目,具体可见 https://github.com/engjose/kona-dependencies, 你可以将kona-dependencies项目克隆下来编译后deploy到自己的私服或者本地仓库. 并且modules 中引入了springboot-sample-web, 详见4

```xml
<?xml version="1.0" encoding="UTF-8"?>

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.kona</groupId>
    <artifactId>springboot-sample</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>springboot-sample-web</module>
    </modules>

    <properties>
        <com.kona.version>1.0-SNAPSHOT</com.kona.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.kona</groupId>
                <artifactId>kona-dependencies</artifactId>
                <version>${com.kona.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <!-- 必须依赖 否则yml无法用@@ 读取属性 -->
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>
    </build>
</project>

```

3.在父项目中创建web module, 在IDEA 中选择刚才新建的项目 右键--->NEW--->Module--->Spring Initializr, 选择Maven, GroupId: com.kona, ArtifactId:springboot-sample-web version:0.0.1-SNAPSHOT   --->勾选Web(Spring Web Starter)

4.修改创建好的springboot-sample-web 项目pom.xml文件, 我们只引入了spring-boot-web 和spring-boot-test, 这样我们一个web项目就构建好了
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>com.kona</groupId>
        <artifactId>springboot-sample</artifactId>
        <version>1.0-SNAPSHOT</version>
    </parent>

    <artifactId>springboot-sample-web</artifactId>
    <version>${com.kona.version}</version>
    <packaging>jar</packaging>

    <properties>
        <start-class>com.kona.springboot.sample.web.SpringbootSampleWebApplication</start-class>
    </properties>

    <dependencies>
        <!-- web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- 测试 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <!-- 配置文件提示 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-configuration-processor</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <mainClass>${start-class}</mainClass>
                </configuration>
                <executions>
                    <execution>
                        <goals>
                            <goal>repackage</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### Web项目测试
1.在springboot-sample-web下创建一个controller包,编写测试类:
```java
@RestController
@RequestMapping("/test")
public class TestController {

    @GetMapping("/hello")
    public String testDemo1() {
        return "Hello Spring Boot";
    }
}
```

2.启动SpringBoot项目: 进入SpringbootSampleWebApplication类中, 运行main方法, 此时springBoot项目已经在启动, 当你看到如下的日志说明已经启动完成
```
2019-06-21 15:05:50.594  INFO 20975 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2019-06-21 15:05:50.598  INFO 20975 --- [           main] c.k.s.s.w.SpringbootSampleWebApplication : Started SpringbootSampleWebApplication in 2.389 seconds (JVM running for 3.011)
```

3.我们访问http://localhost:8080/test/hello 已经出现了Hello Spring Boot, 至此我们没有配置一个web.xml 没有配置servlet,我们的web项目已经起来了, 是不是很酷

### 启动Banner
SpringBoot启动的时候会有一个图标我们称之为Banner, 原始图形如下: 这个是可以修改的, 如果我需要我们可以自行修改

```dsconfig
  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.1.5.RELEASE)
```

springBoot约定可以在src/resources下面创建banner.txt 或者banner.png等图片, 此时我们创建一个banner.txt的文件,内容如下(可以借助以下网址生成: http://www.network-science.de/ascii/)
```dsconfig
 __
/\ \
\ \ \/'\     ___     ___      __
 \ \ , <    / __`\ /' _ `\  /'__`\
  \ \ \\`\ /\ \L\ \/\ \/\ \/\ \L\.\_
   \ \_\ \_\ \____/\ \_\ \_\ \__/.\_\
    \/_/\/_/\/___/  \/_/\/_/\/__/\/_/

     :: Spring Boot ::        (v2.1.5.RELEASE)
     :: Auth        ::        Yuan.Pan
```

此时启动项目发现启动内容Banner已经变成了Kona了, 通过这篇文章你是不是已经领略到了SpringBoot的便捷与开箱即用. 不要急躁,我们会慢慢的解开springBoot这层神秘的面纱