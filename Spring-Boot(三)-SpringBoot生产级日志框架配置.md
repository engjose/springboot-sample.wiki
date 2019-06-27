### SpringBoot日志框架选择
在日常开发中, 日志充当着无比重要的角色. 当我们的代码出现问题时, 我相信第一时间你肯定是去查看日志有什么异常. 既然日志这么重要, 那如何在spring-boot中优雅的配置日志也显的极其重要, 接下来我们就一起学习下spring-boot中如何使用日志.

### SpringBoot默认日志框架
SLF4J——Simple Logging Facade For Java，它是一个针对于各类Java日志框架的统一Facade抽象. 其实现有很多,比如log4j, logback，commons-logging..., 而spring-boot默认采用了logback来记录日志

### 日志结构
```
2019-06-27 22:26:32.991  INFO 13768 --- [           main] c.k.s.s.w.SpringbootSampleWebApplication : The following profiles are active: dev
2019-06-27 22:26:33.910  INFO 13768 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2019-06-27 22:26:33.934  INFO 13768 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
```
>1.时间日期：精确到毫秒
>
>2.日志级别：ERROR, WARN, INFO, DEBUG or TRACE
>
>3.进程ID
>
>4.分隔符：--- 标识实际日志的开始
>
>5.线程名：方括号括起来（可能会截断控制台输出）
>
>6.Logger名：通常使用源代码的类名
>
>7.日志内容

### 开始使用
在spring-boot中我们不需要显示的去引用spring-boot-starter-logging 的包, 因为spring-boot-starter 包已经包含了日志, 如果没有starter我们需要手动引入如下依赖
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-logging</artifactId>
</dependency>
```

<font color='blue'>日志级别的划分:</font>
TRACE < DEBUG < INFO < WARNING < ERROR < FATAL, 如果我们配置了INFO级别的日志,那么 级别低于INFO的都不会输出, spring-boot默认配置的就是INFO, 即就是输出 INFO , WARNING, ERROR, FATAL级别的日志

<font color='blue'>改变日志的打印级别:</font>
>1.在运行命令后加入--debug标志，如： java -jar springboot-sample.jar --debug
>
>2.在application.properties中配置debug=true，该属性置为true的时候，核心Logger（包含嵌入式容器、hibernate、spring）会输出更多内容，但是你自己应用的日志并不会输出为DEBUG级别。

### 最佳实践
我们一般在项目中都会创建一个日志配置的xml来管理我们的日志配置(优先于ApplicationContext创建), 如果我们使用的是logback, 官方推荐使用logback-spring.xml 这样的命名, 我们只需要在spring-boot中按照上面默认的命名规则，并且放在src/main/resources下面即可。

<font color='blue'>解析logback-spring.xml文件:</font>
>1.以下的xml配置是在工作中个人认为比较好的一种最佳实践,输出会依赖如何优雅的划分项目结构,后面会说
>
>2.根节点configuration包含的属性
>- scan:当此属性设置为true时，配置文件如果发生改变，将会被重新加载，默认值为true。
>- scanPeriod:设置监测配置文件是否有修改的时间间隔，如果没有给出时间单位，默认单位是毫秒。当scan为true时，此属性生效。默认的时间间隔为1分钟。
>- debug:当此属性设置为true时，将打印出logback内部日志信息，实时查看logback运行状态。默认值为false。
>
>3.设置变量property, 以下配置中设置了几个属性, 分别都给出了注释,可以进行参考和根据实际情况自行变动
>
>4.子节点appender, appender用来格式化日志输出节点，有俩个属性name和class，class用来指定哪种输出策略，常用就是控制台输出策略和文件输出策略。encoder表示对日志进行编码：
>- %d{HH: mm:ss.SSS}——日志输出时间
>- %thread——输出日志的进程名字，这在Web应用以及异步任务处理中很有用
>- %-5level——日志级别，并且使用5个字符靠左对齐
>- %logger{80}——日志输出者的名字,一般是类名
>- %msg——日志消息
>- %n——平台的换行符
>
>5.子节点root: 必选节点，用来指定最基础的日志输出级别，只有一个level属性。
>
>6.子节点logger: 用来设置某一个包或者具体的某一个类的日志打印级别、以及指appender。
>- name:用来指定受此loger约束的某一个包或者具体的某一个类。
>- level:用来设置打印级别，大小写无关：TRACE, DEBUG, INFO, WARN, ERROR, ALL 和 OFF，还有一个特俗值INHERITED或者同义词NULL，代表强制执行上级的级别。如果未设置此属性，那么当前loger将会继承上级的级别。
>- addtivity:是否向上级loger传递打印信息。默认是true
>
>7.这里将日志输出分为restful.log(rpc日志), root.log(根日志), mq.log(消息日志), db.log(数据层日志), biz.log(业务层日志), 项目结构划分为web, service, integration(集成消息 && rpc模块), common(公共模块), dao... 具体可以根据自己的项目结构划分

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="60 seconds" debug="false">
    <!-- 应用ID属性 -->
    <property name="appId" value="spring-boot-sample" />

    <!-- 默认日志保存历史时间:天 -->
    <property name="defaultMaxHistoryTime" value="15" />

    <!-- 默认单个文件大小 -->
    <property name="defaultMaxFileSize" value="50MB" />

    <!--日志路径: -/tmp 指定了文件目录,根据实际情况指定 -->
    <property name="log.home" value="${appLogHome:-/tmp}" />
    <property name="log.base" value="${log.home}/logs/${appId}" />

    <!-- 日志输出格式 -->
    <property name="FILE_PATTERN" value="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level--- [%t] %logger{80} :%msg%n" />

    <!-- logstash 输出格式 -->
    <property name="LOGSTASH_LOG_PATTERN" value="[%level] [%date{ISO8601}] [%logger] [%thread] [%c] %msg%n" />

    <!-- Logstash接入节点 -->
    <appender name="LOGSTASH-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/logstash/logstash.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <FileNamePattern>${log.base}/logstash/%d{yyyy-MM-dd}/%d{yyyy-MM-dd}_logstash.log</FileNamePattern>
        </rollingPolicy>
        <encoder>
            <pattern>${LOGSTASH_LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- REST报文输出节点 -->
    <appender name="REST-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/restful.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/restful.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- JDBC输出节点 -->
    <appender name="JDBC-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/jdbc.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/jdbc.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- JDBC SLOW LOG -->
    <appender name="SLOW-JDBC-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/jdbc-slow.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/jdbc-slow.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- BIZ输出节点 -->
    <appender name="BIZ-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/biz.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/biz.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- MQ输出节点 -->
    <appender name="MQ-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/mq.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/mq.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- 根输出节点 -->
    <appender name="ROOT-APPENDER" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>${log.base}/root.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>${log.base}/%d{yyyy-MM-dd}/root.%d{yyyy-MM-dd}-%i.log</fileNamePattern>
            <maxHistory>${defaultMaxHistory}</maxHistory>
            <TimeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <MaxFileSize>${defaultMaxFileSize}</MaxFileSize>
            </TimeBasedFileNamingAndTriggeringPolicy>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_PATTERN}</pattern>
        </encoder>
    </appender>


    <!--#### 异步日志输出节点包装 ####-->
    <appender name ="ASYNC-LOGSTASH-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>20480</queueSize>
        <appender-ref ref ="LOGSTASH-APPENDER"/>
    </appender>

    <appender name ="ASYNC-REST-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>40960</queueSize>
        <appender-ref ref ="REST-APPENDER"/>
    </appender>


    <appender name ="ASYNC-JDBC-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>81920</queueSize>
        <appender-ref ref ="JDBC-APPENDER"/>
    </appender>

    <appender name ="ASYNC-SLOW-JDBC-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>81920</queueSize>
        <appender-ref ref ="SLOW-JDBC-APPENDER"/>
    </appender>

    <appender name ="ASYNC-BIZ-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>40960</queueSize>
        <appender-ref ref ="BIZ-APPENDER"/>
    </appender>

    <appender name ="ASYNC-MQ-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>40960</queueSize>
        <appender-ref ref ="MQ-APPENDER"/>
    </appender>

    <appender name ="ASYNC-ROOT-APPENDER" class= "ch.qos.logback.classic.AsyncAppender">
        <discardingThreshold>0</discardingThreshold>
        <queueSize>10240</queueSize>
        <appender-ref ref ="ROOT-APPENDER"/>
    </appender>

    <!--#### logger包装 ####-->

    <!--#### JDBC Logger ####-->
    <logger name="com.alibaba.druid" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="druid.sql.DataSource" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="druid.sql.Connection" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="druid.sql.Statement" level="debug" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="druid.sql.ResultSet" level="error" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="Sharding-JDBC-SQL" level="info" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="org.apache.ibatis.logging.slf4j" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="org.springframework.jdbc.datasource" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="org.mybatis.spring.transaction" level="off" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- slow log -->
    <logger name="com.alibaba.druid.filter.stat.StatFilter" level="error" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-SLOW-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!--#### BIZ-APPENDER ####-->

    <!-- web -->
    <logger name="com.kona.springboot.sample.web" level="info" additivity="false">
        <appender-ref ref="ASYNC-BIZ-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- service -->
    <logger name="com.kona.springboot.sample.service" level="info" additivity="false">
        <appender-ref ref="ASYNC-BIZ-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- common -->
    <logger name="com.kona.springboot.sample.common" level="info" additivity="false">
        <appender-ref ref="ASYNC-BIZ-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- feign -->
    <logger name="com.kona.springboot.sample.integration.feign" level="info" additivity="false">
        <appender-ref ref="ASYNC-REST-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!--mq-->
    <logger name="com.kona.springboot.sample.integration.stream" level="info" additivity="false">
        <appender-ref ref="ASYNC-MQ-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- db -->
    <logger name="com.kona.springboot.sample.dao" level="info" additivity="false">
        <appender-ref ref="ASYNC-JDBC-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!-- config -->
    <logger name="com.kona.springboot.sample.config" level="info" additivity="false">
        <appender-ref ref="ASYNC-ROOT-APPENDER"/>
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <logger name="com.netflix.util.concurrent" level="warn" additivity="false">
        <appender-ref ref="ASYNC-ROOT-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </logger>

    <!--#### ROOT Logger ####-->
    <root level="INFO">
        <appender-ref ref="ASYNC-ROOT-APPENDER" />
        <appender-ref ref="ASYNC-LOGSTASH-APPENDER" />
    </root>

</configuration>
```

### 多环境日志配置
在日常开发中我们可能需要将不同环境的日志配置不一样, 比如开发环境喜欢输出到控制台, prd等环境让其输出到特定文件,这时候我们可以配置不同的logback-spring-{env}.xml, 比如:
logback-spring-dev.xml, logback-spring-qa.xml, logback-spring-stg.xml, logback-spring-prd.xml, 我们这时候可以在每一个环境的配置文件中指定具体的日志框架配置:
```yaml
logging:
  config: classpath:logback-spring-dev.xml
```
下面我会给一份dev环境总结的日志框架配置, 其他环境一般都同prd,这里就不在多说, 工欲善其事必先利其器, 日志对我们来说尤为重要, 我们只有充分的理解日志的每一个配置才能更好的使用它, 帮助我们减少很多工作量.

dev环境xml, 我们启动qa && dev环境发现qa将日志输出到文件, dev打印到控制台:mvn spring-boot:run -Dspring.profiles.active=qa  && mvn spring-boot:run -Dspring.profiles.active=dev


```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration scan="true" scanPeriod="60 seconds" debug="false">
    <conversionRule conversionWord="clr" converterClass="org.springframework.boot.logging.logback.ColorConverter" />

    <property name="CONSOLE_LOG_PATTERN" value="%d{yyyy-MM-dd HH:mm:ss.SSS} %clr(%-5level) %clr(&#45;&#45;&#45;) [%clr(%t){faint}] %cyan(%logger{80}) :%msg%n" />

    <appender name="ROOT_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <withJansi>true</withJansi>
        <encoder>
            <pattern>${CONSOLE_LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <logger name="com.netflix.util.concurrent" level="warn" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <logger name="com.kona.springboot.sample" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <logger name="org.springframework.jdbc.datasource" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <logger name="org.apache.ibatis.logging.slf4j" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE" />
    </logger>


    <logger name="com.github.ov.framework.cloud.dao" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE" />
    </logger>


    <logger name="druid.sql.DataSource" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>


    <logger name="druid.sql.Statement" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>


    <logger name="druid.sql.ResultSet" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <!-- slow log -->
    <logger name="com.alibaba.druid.filter.stat.StatFilter" level="error" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <!-- mybatis -->
    <logger name="org.mybatis.spring" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <logger name="org.mybatis.spring.transaction" level="debug" additivity="false">
        <appender-ref ref="ROOT_CONSOLE"/>
    </logger>

    <root level="info">
        <appender-ref ref="ROOT_CONSOLE"/>
    </root>
</configuration>
```