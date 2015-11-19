1.	登陆的请求为POST请求方式，如果想要修改为get或者其他，需要重写provider方法。
2.	UsernamePasswordAuthenticationFilter：spring security自己进行登陆验证的类
3.	式hasIpAddress是一个附加的内建表达式，?？？？
4.	如果FilterInvocationSecurityMetadataSource 中的getAttributes(Object object)方法返回null的话，AccessDecissionManager就不会起作用了，可查看代码：
spring-security-web-3.2.3.RELEASE.jar 
org.springframework.security.web.access.intercept.FilterSecurityInterceptor
spring-security-core-3.2.3.RELEASE.jar
org.springframework.security.access.intercept.AbstractSecurityInterceptor
protected InterceptorStatusToken beforeInvocation(Object object){
	..............
			if (attributes == null || attributes.isEmpty()) {
             	.............. 
     return null;  
				.............. 
     		}
			..............
			try {
this.accessDecisionManager.decide(authenticated, object, attributes);
        		}
			..............
}
5.	getSecureObjectClass????
6.	  
a)	（1）ChannelProcessingFilter，如果你访问的channel错了，那首先就会在channel之间进行跳转，如http变为https。
b)	       （2）SecurityContextPersistenceFilter，这样的话在一开始进行request的时候就可以在SecurityContextHolder中建立一个SecurityContext，然后在请求结束的时候，任何对SecurityContext的改变都可以被copy到HttpSession。
c)	       （3）ConcurrentSessionFilter，因为它需要使用SecurityContextHolder的功能，而且更新对应session的最后更新时间，以及通过SessionRegistry获取当前的SessionInformation以检查当前的session是否已经过期，过期则会调用LogoutHandler。
d)	       （4）认证处理机制，如UsernamePasswordAuthenticationFilter，CasAuthenticationFilter，BasicAuthenticationFilter等，以至于SecurityContextHolder可以被更新为包含一个有效的Authentication请求。
e)	       （5）SecurityContextHolderAwareRequestFilter，它将会把HttpServletRequest封装成一个继承自HttpServletRequestWrapper的SecurityContextHolderAwareRequestWrapper，同时使用SecurityContext实现了HttpServletRequest中与安全相关的方法。
f)	       （6）JaasApiIntegrationFilter，如果SecurityContextHolder中拥有的Authentication是一个JaasAuthenticationToken，那么该Filter将使用包含在JaasAuthenticationToken中的Subject继续执行FilterChain。
g)	       （7）RememberMeAuthenticationFilter，如果之前的认证处理机制没有更新SecurityContextHolder，并且用户请求包含了一个Remember-Me对应的cookie，那么一个对应的Authentication将会设给SecurityContextHolder。
h)	       （8）AnonymousAuthenticationFilter，如果之前的认证机制都没有更新SecurityContextHolder拥有的Authentication，那么一个AnonymousAuthenticationToken将会设给SecurityContextHolder。
i)	       （9）ExceptionTransactionFilter，用于处理在FilterChain范围内抛出的AccessDeniedException和AuthenticationException，并把它们转换为对应的Http错误码返回或者对应的页面。
j)	       （10）FilterSecurityInterceptor，保护Web URI，并且在访问被拒绝时抛出异常。
