#  From Placing a Request to Getting a Response 

## 1) A Look at web.xml 

 When you place a GET request to get a list of patients for instance, how does Jersey know where to look at ? 
 
The answer is **web.xml**. 

Let's look at the following URL:_ http://localhost:8080/patient_portal/webapi/patients

1) The first piece is the** localhost:8080**. This simply means that tomcat is running on your machine. So, whatever is deployed to the tomcat has to start with localhost:8080. 

2) The second piece after the localhost:8080 is the application context **(/patient_portal)** . This name does not necessarily have to be the same as the name of your project. You can rename it in tomcat. Also, if you just run the following URL: http://localhost:8080/patient_portal/, then you will get the content of index.jsp since it's the default page. 

3) Next, we have **/webapi/**.  This means that the project is configured to accept REST API request after **/webapi/**. To explain this piece, let's look at the web.xml: 

    > <web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
>      xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
>         <servlet>
>              <servlet-name>Jersey Web Application</servlet-name>
>              <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
>              <init-param>
>                   <param-name>jersey.config.server.provider.packages</param-name>
>                  <param-value>imran.patient_portal.resources</param-value>
>              </init-param>
>         <load-on-startup>1</load-on-startup>
>       </servlet>
>      <servlet-mapping>
>         <servlet-name>Jersey Web Application</servlet-name>
>         <url-pattern>/webapi/*</url-pattern>
>      </servlet-mapping>
>     </web-app>

In the web.xml above, there is one pre-configured Servlet which is mapped to /webapi/. So, whenever a URL request is received that contains /webapi/, the ServletContainer will handle the request. 

4) The last piece of the URL is the **/patients** . At this point, Jersey expects there to be a class with @Param("patients") annotations inorder to hand over the responsibility of code execution to that class. So,the developer will create a class which contains the annotation mentioned in the URL. 

