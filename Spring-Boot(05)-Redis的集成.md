### 背景
Spring Boot除了接入了默认的持久层框架以外, 也封装了各种中间件, 其中就包括缓存Redis的集成. 随着Spring Boot2.x的到来，Spring Boot 对Redis的支持不仅仅是丰富了它的API，更是替换掉底层Jedis的依赖，取而代之换成了Lettuce(生菜). 

### Redis客户端---Lettuce
Lettuce 和 Jedis 的都是连接Redis Server的客户端程序。Jedis在实现上是直连redis server，多线程环境下非线程安全，除非使用连接池，为每个Jedis实例增加物理连接。Lettuce基于Netty的连接实例（StatefulRedisConnection），可以在多个线程间并发访问，且线程安全，满足多线程环境下的并发访问，同时它是可伸缩的设计，一个连接实例不够的情况也可以按需增加连接实例。

### Redis客户端---Redisson(https://github.com/redisson/redisson)
Redisson是架设在Redis基础上的一个Java驻内存数据网格（In-Memory Data Grid）。充分的利用了Redis键值数据库提供的一系列优势，基于Java实用工具包中常用接口，为使用者提供了一系列具有分布式特性的常用工具类

### Spring Cache
SpringCache是一种缓存实现的通用技术，基于Spring提供的Cache框架，让开发者更容易将自己的缓存实现高效便捷的嵌入到自己的项目中。当然，SpringCache也提供了本身的简单实现NoOpCacheManager、ConcurrentMapCacheManager 等。通过SpringCache，可以快速嵌入自己的Cache实现。具体的深入理解可以见这篇博客(https://www.cnblogs.com/yueshutong/p/9381540.html)

### Spring Boot接入
我们这里选择Spring Boot + Redis + Redisson + SpringCache
* 引入依赖jar包

```xml
            <dependency>
                <groupId>org.redisson</groupId>
                <artifactId>redisson-spring-boot-starter</artifactId>
                <version>3.10.4</version>
            </dependency>
```
* 添加redis config配置

```java
@Configuration
public class RedisConfig {

    @Bean(destroyMethod = "shutdown")
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer().setAddress("redis://127.0.0.1:6379").setConnectTimeout(5000);
        return Redisson.create(config);
    }

    @Bean
    public RedissonConnectionFactory redissonConnectionFactory() {
        Config config = new Config();
        config.useSingleServer()
                .setAddress("redis://127.0.0.1:6379")
                .setConnectTimeout(5000);
        RedissonClient redissonClient = Redisson.create(config);
        return new RedissonConnectionFactory(redissonClient);
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedissonConnectionFactory redisConnectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();

        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        objectMapper.enableDefaultTyping(ObjectMapper.DefaultTyping.NON_FINAL);
        Jackson2JsonRedisSerializer jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer<>(Object.class);
        jackson2JsonRedisSerializer.setObjectMapper(objectMapper);

        template.setKeySerializer(jackson2JsonRedisSerializer);
        template.setValueSerializer(jackson2JsonRedisSerializer);
        template.setConnectionFactory(redisConnectionFactory);
        return template;
    }

    // 当然这里也可以采用Redisson提供的 CacheManager 只不过Redisson 提供的只支持缓存hash类型的数据
    @SuppressWarnings("all")
    @Bean
    public RedisCacheManager getRedisCacheManager(RedisConnectionFactory connectionFactory){
        RedisCacheWriter cacheWriter = RedisCacheWriter.lockingRedisCacheWriter(connectionFactory);

        // 修改序列化
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        objectMapper.enableDefaultTyping(ObjectMapper.DefaultTyping.NON_FINAL);
        Jackson2JsonRedisSerializer jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer<>(Object.class);
        jackson2JsonRedisSerializer.setObjectMapper(objectMapper);

        RedisSerializationContext.SerializationPair<Object> pair = RedisSerializationContext.SerializationPair.fromSerializer(jackson2JsonRedisSerializer);
        RedisCacheConfiguration defaultCacheConfig = RedisCacheConfiguration.defaultCacheConfig().serializeValuesWith(pair).entryTtl(Duration.ofSeconds(5));

// user 缓存空间, 设置了缓存的前缀是USER: 缓存过期时间是30秒        
RedisCacheConfiguration userCacheConf = RedisCacheConfiguration.defaultCacheConfig().serializeValuesWith(pair).entryTtl(Duration.ofSeconds(30)).prefixKeysWith("USER:");

        Map<String, RedisCacheConfiguration> map = new HashMap<>();
        map.put("user", userCacheConf);
        return new RedisCacheManager(cacheWriter, defaultCacheConfig, map, false);
    }
}
```

* 业务使用: 我们创建一个UserInfoService, 接入Redis来查询用户信息, 注意这里的value表示缓存的空间,对应配置中的userCacheConf, key表示区分键
```java
    @Cacheable(value = "user", key = "#id")
    public UserInfo getUserInfo(String id) {
        return userInfoDao.selectByPrimaryKey(id);
    }

    @CacheEvict(value = "user", key = "#record.id", beforeInvocation = true)
    public void updateUser(UserInfo record) {
        userInfoDao.updateByPrimaryKeySelective(record);
    }
```
* 打印日志验证: 经过几次请求查询UserInfo 发现只有第一次查询走了DB后面的都直接从缓存中查询数据

```bash
2019-07-21 14:17:21.035 DEBUG --- [qtp479442206-37] org.mybatis.spring.transaction.SpringManagedTransaction :JDBC Connection [com.alibaba.druid.proxy.jdbc.ConnectionProxyImpl@2e70ed97] will not be managed by Spring
2019-07-21 14:17:21.035 DEBUG --- [qtp479442206-37] com.kona.springboot.sample.web.dao.UserInfoDao.selectByPrimaryKey :==>  Preparing: select id, username, password, openid, role, create_time, update_time from user_info where id = ? 
2019-07-21 14:17:21.035 DEBUG --- [qtp479442206-37] com.kona.springboot.sample.web.dao.UserInfoDao.selectByPrimaryKey :==> Parameters: 1(String)
2019-07-21 14:17:21.039 DEBUG --- [qtp479442206-37] com.kona.springboot.sample.web.dao.UserInfoDao.selectByPrimaryKey :<==      Total: 1
```


