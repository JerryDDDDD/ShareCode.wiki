# IP 接口限流

- ip 接口限流实现思路

  > 借用Spring Aop实现, 在接口上切片. 当请求来是拦截请求, 以IP为key在redis中创建记录, 用来统计单位时间类该Ip访问的次数, 超过次数限制抛出异常拒绝访问.

- 代码实现:

  ```java
      @Before("IPLimitAspect()")
      public void doBefore(JoinPoint joinPoint) {
          // 获取切点参数
          Map<String, Object> annotationArgs = getAnnotationArgs(joinPoint);
          HttpServletRequest request = ((ServletRequestAttributes) RequestContextHolder.getRequestAttributes()).getRequest();
          String remoteHost = request.getRemoteHost();
          logger.info("远端地址是:" + remoteHost);
          // 判断是否需要拦截请求
          Boolean stop = isStop(request, Integer.valueOf(annotationArgs.get(MAXTIME).toString()), Long.valueOf(annotationArgs.get(TIME_OUT).toString()),
                  TimeUnit.valueOf(annotationArgs.get(TIMEUNIT).toString()));
          if (stop) {
              throw new IPLimitException("访问限制");
          }
      }
  ```

  1. 获取注解中的参数值
  2. 验证是否超过单位时间内的限定次数
  3. 超过则抛出异常

- 切片

  ```java
  package work.layman.ipLimit.aop;
  
  import java.lang.annotation.*;
  import java.util.concurrent.TimeUnit;
  
  @Retention(RetentionPolicy.RUNTIME)
  @Target(ElementType.METHOD)
  public @interface IPLimit {
      int MAXTIME() default 10;
  
      int TIMEOUT() default 60;
  
      TimeUnit timeUnit() default TimeUnit.SECONDS;
  }
  ```

- 获取切点参数

  ```
     private Map<String, Object> getAnnotationArgs(JoinPoint proceedingJoinPoint) {
          Class target = proceedingJoinPoint.getTarget().getClass();
          Method[] methods = target.getMethods();
          String methodName = proceedingJoinPoint.getSignature().getName();
          for (Method method : methods) {
              if (method.getName().equals(methodName)) {
                  Map<String, Object> result = new HashMap<>();
                  IPLimit ipLimit = method.getAnnotation(IPLimit.class);
                  result.put(MAXTIME, ipLimit.MAXTIME());
                  result.put(TIME_OUT, ipLimit.TIMEOUT());
                  result.put(TIMEUNIT, ipLimit.timeUnit());
                  return result;
              }
          }
          return null;
      }
  ```


- 判断是否需要拦截请求

  ```
      private Boolean isStop(HttpServletRequest request, Integer maxTime, Long expireTime, TimeUnit timeUnit) {
          String ip = request.getHeader("x-forwarded-for");
          if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip) || "null".equals(ip)) {
              ip = "" + request.getHeader("Proxy-Client-IP");
          }
          if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip) || "null".equals(ip)) {
              ip = "" + request.getHeader("WL-Proxy-Client-IP");
          }
          if (ip == null || ip.length() == 0 || "unknown".equalsIgnoreCase(ip) || "null".equals(ip)) {
              ip = "" + request.getRemoteAddr();
          }
  
          // redis key
          String key = prefix + ip;
  
          boolean flag = redisTemplate.hasKey(key);
          if (flag) {
              redisTemplate.boundValueOps(key).increment(1);
              redisTemplate.expire(key, EXPIRATIONTIME_SECONDS, TimeUnit.SECONDS);
              String sumVal = redisTemplate.opsForValue().get(key);
              if (Integer.valueOf(sumVal) > maxTime) {
                  logger.warning("第" + sumVal + "次请求,请求失败");
                  return true;
              }
          } else {
              redisTemplate.opsForValue().set(key, "1", expireTime, timeUnit);
          }
          String num = redisTemplate.opsForValue().get(key);
          logger.info("第" + num + "次请求,请求成功");
          return false;
      }
  ```
