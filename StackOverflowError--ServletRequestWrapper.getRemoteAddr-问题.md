# reason ： spring mvc requestMapping value  duplication of name pageName 

* 如果 spring mvc的controller的RequestMapping的value与资源的名称重名，会导致springmvc 不停的来来回跳转到指定的资源页面，然后过滤器链会无限叠加执行，直到内存溢出，会出现：
`Caused by: java.lang.StackOverflowError`
        `at javax.servlet.ServletRequestWrapper.getRemoteAddr(ServletRequestWrapper.java:260)`
        `at javax.servlet.ServletRequestWrapper.getRemoteAddr(ServletRequestWrapper.java:260) `

# 解决方案：
       RequestMapping的值修改一下，只要与返回的ModelAndValue里面的页面的名称不同即可，或是路径不同也可以。