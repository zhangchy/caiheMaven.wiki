#Thymleaf模板引擎：
	Thymleaf是一个支持html原型的自然引擎，它在html标签增加额外的属性来达到模板+数据的展示方式，
    Th标签简单表达式举例：
	注th标签的引用就是首先要注入标签头，xmlns:th="http://www.thymeleaf.org"放入html标签内就可以了
    ${…} 例如th:value=”${user.name}” 直接取对象里面的属性
		<input type="text" name="userName" value="James Carrot" th:value="${test}" />
    *{name} 例如 th:text=”*{name}” 选择表达式，一般是th:object之后,直接取object里面的属性，如果没有选取对象，其功能等同于        ${…}.
        <div th:object="${user}">
	   <span th:text="*{age}"></span>
        </div>
    @{…} 例如th:href=”@{/xxx/xxx(id=${user.id})}”,会自动进行url-encoding格式处理。里面可以是需要计算的表达式。
    #{…}，i18n国际化
	在页面中使用变量：
		th:value="${test}"
	thymeleaf提供的内置变量
		内置变量包括：
		   #dates：java.util.Date的功能方法类。例如 th:text="${#dates.format(today, 'yyyy-MM-dd')}
                   #calendars:类似#dates，面向java.util.Calendar
	           #numbers:格式化数字的功能方法类。例如 th:text=”${#numbers.format…}”
	           #strings：字符串对象的功能类，contains,startWiths,prepending/appending等等。
	           #objects:对objects的功能类操作。
	           #bools:对布尔值求值的功能方法。
                   #arrays：对数组的功能类方法。
                   #lists:对lists功能类方法  
                   #sets
                   #maps
                   #aggregates:对数组或者集合创建聚合的功能方法，
                  th:text="${#aggregates.sum(o.orderLines.{purchasePrice * amount})}"
                  #messages:在变量表达式中获取外部信息的功能类方法。
                  #ids：处理可能重复的id属性的功能类方法。
	     简单的表达式：
		 #{} 国际化，${} 取变量值，@{} 路径值设置，*{}选择表达式  
             运算方法
   		 + 字符串相加，+ - * / % 计算，< 、>、 >=、<=比较 ，and、or逻辑，== 、!=等于操作
             条件表达式
	         if ? then : else ---> A ? B : C  例如： th:class="${row.even}? 'even' : 'odd'"
	     还可以省略else部分，当表达式结果为false，返回null，否则返回'alt'
	        (if) ? (then)   -----> A ? B     例如：th:class="${row.even}? 'alt'
                (if) ? : (then)    A ?: B  ---> A不为null，则取A，否则取B  例如：th:text="*{age}?: '(no age specified)' 
            其他
               th:utext，和th:text的区别是"unescaped text"。是否保留空格
               th:with,定义变量，th:with="isEven=${prodStat.count}%2==0"，定义多个变量可以用逗号分隔。
               th:attr，设置标签属性，多个属性可以用逗号分隔，比如th:attr=src=@{/image/aa.jpg},title=#{logo}
              th:each, 循环，<tr th:each="user,userStat:${users}">
	      例如：
                 模板中进行遍历，每次遍历生成一个tr，td列取到的对象为当前遍历到的对象
                <tr th:each="prod : ${prods}">
                   <td th:text="${prod.name}">Onions</td>
                   <td th:text="${prod.price}">2.41</td>
                   <td th:text="${prod.inStock}? #{true} : #{false}">yes</td>
                </tr>
               th:if th:unless,如果
              当th:if条件成立时，该标签中其它th:*标签才会发挥作用，如果条件不成立，则th:*不会执行
	     th:remove 
           推荐：
	http://www.blogjava.net/bjwulin/archive/2013/02/07/395234.html

http://www.4byte.cn/question/127725/spring-4-framework-internationalization-not-identify-message-from-resource-properties-file-with-thymeleaf.html

doT:
http://www.cnblogs.com/kuikui/p/3505768.html 
  
