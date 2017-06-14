# 1. Core Components

O Spring MVC define os seguintes componentes principais:

![Principais Componentes do Spring MVC](resources/core_components.jpg)
> **Figura 1** - Core Components do Spring MVC.

# 2. Dispatcher Servlet

Qualquer que seja a requisição do cliente (URL) ele intercepta antes de passar o Objeto de Requisição para a Controller. O arquivo de configuração _Web Configuration_ possui a definição de como o Servlet deve ser invocado para as requisições.

Segue um exemplo do arquivo _web.xml_ para invocar o Servlet:

```XML
<?xml version='1.0' encoding='UTF-8'?>
    <web-app version='2.4'>

    <servlet>
        <servlet-name>dispatcher</servlet-name>
        <servlet-class>
            org.springframework.web.servlet.DispatcherServlet
        </servlet-class>
        <load-on-startup>2</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>dispatcher</servlet-name>
        <url-pattern>*.*</url-pattern>
    </servlet-mapping>

</web-app>
```

# 3. Handler Mappings

Componentes que implementam a interface HandlerMapping são responsáveis por definir um mapeamento entre as requisições do cliente e os objetos _handler_. Esse objetos, por sua vez, redirecionam para uma controller. A interface pode ser implementada por desenvolvedores para prover estratégias de mapeamento customizadas. Alguns dos componentes definidos pelo framework, são descritos a seguir.

![Handler Mappings](resources/handler_mappings.png)
> **Figura 2** - Handler Mappings.

## 3.1. SimpleUrlHandlerMapping
Esse componente permite um mapeamento direto e declarativo entre objetos bean e URLs ou entre nomes bean e URLs. Segue um exemplo de um mapeamento entre as requisições “/simpleUrlWelcome” e “/*/simpleUrlWelcome” para um bean "welcome".

```Java
@Configuration
public class SimpleUrlHandlerMappingConfig {
 
    @Bean
    public SimpleUrlHandlerMapping simpleUrlHandlerMapping() {
        SimpleUrlHandlerMapping simpleUrlHandlerMapping
          = new SimpleUrlHandlerMapping();
         
        Map<String, Object> urlMap = new HashMap<>();
        urlMap.put("/simpleUrlWelcome", welcome());
        simpleUrlHandlerMapping.setUrlMap(urlMap);
         
        return simpleUrlHandlerMapping;
    }
 
    @Bean
    public WelcomeController welcome() {
        return new WelcomeController();
    }
}
```

Na configuração XML:

```XML
<bean class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <value>
            /simpleUrlWelcome=welcome
            /*/simpleUrlWelcome=welcome
        </value>
    </property>
</bean>
<bean id="welcome" class="com.baeldung.WelcomeController" />
```
Uma alternativa relação ao XML seria:

```XML
<bean class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <props>
            <prop key="/simpleUrlWelcome">welcome</prop>
            <prop key="/*/simpleUrlWelcome">welcome</prop>
        </props>
    </property>
</bean>
```

## 3.2. BeanNameUrlHandlerMapping

Esse componente é a implementação default do HandlerMapping. Ele mapeia URLs requisitadas para beans com o mesmo nome. Por exemplo, um URL "/foo" é mapeado para um bean chamado "/foo". Segue um exemplo com uma URL "/beanNameUrl":

```Java
@Configuration
public class BeanNameUrlHandlerMappingConfig {
    @Bean
    BeanNameUrlHandlerMapping beanNameUrlHandlerMapping() {
        return new BeanNameUrlHandlerMapping();
    }
 
    @Bean("/beanNameUrl")
    public WelcomeController welcome() {
        return new WelcomeController();
    }
}
```

```XML
<bean class="org.springframework.web.servlet.handler.BeanNameUrlHandlerMapping" />
<bean name="/beanNameUrl" class="com.baeldung.WelcomeController" />
```

# 4. Controllers

Controllers são componentes chamados pelo _Dispatcher Servlet_ para executar alguma lógica de negócio. O Spring MVC provê uma variedade de componentes controllers, cada qual para um propósito específico. Todos eles implementam a interface Controller. Segue alguns exemplos de componentes controller.

![Componentes Controller](resources/controller_components.png)
> **Figura 3** - Controller components.

## 4.1. AbstractController

Todos os componentes do tipo controller herdam de _AbstractController_. O programador pode extender essa classe e implementar a sua própria controller a partir do zero. Isso pode ser feito para simplesmente retornar um recurso para o cliente, sem verificar os parâmetros da requisição.

```Java
public class ABSController extends AbstractController { 
  
 @Override
protected ModelAndView handleRequestInternal(HttpServletRequest request,
 HttpServletResponse response) throws Exception {

  String Mess = "Abstract Controller Test"; 
  ModelAndView modelAndView = new ModelAndView("abscontroller"); //buscar pela view "abscontroller"
  modelAndView.addObject("message", Mess);//adicionar o valor de Mess ao atributo "message" definido na view
  return modelAndView;
  }
}
```

## 4.2. ParameterizableViewController
Essa controller não requer o uso de uma classe, enviando uma requisição diretamente para uma view. Basta declarar um bean _ParameterizableViewController_ e especificar o nome da view através da propriedade _viewName_.

```XML
<bean class="org.springframework.web.servlet.handler.SimpleUrlHandlerMapping">
    <property name="mappings">
        <props>
            <prop key="/welcome.htm">welcomeController</prop>
        </props>
    </property>
</bean>

<bean name="welcomeController" class="org.springframework.web.servlet.mvc.ParameterizableViewController">
    <property name="viewName" value="WelcomePage" />
</bean>

<bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver" >
    <property name="prefix">
        <value>/WEB-INF/pages/</value>
    </property>
    <property name="suffix">
        <value>.jsp</value>
    </property>
</bean>
```

## 4.3. MultiActionController

O _MultiActionController_ é usado para agrupar ações relacionadas em um único controller.

```Java
public class CustomerController extends MultiActionController{

	public ModelAndView add(HttpServletRequest request,
		HttpServletResponse response) throws Exception {

		return new ModelAndView("CustomerPage", "msg","add() method");

	}

	public ModelAndView delete(HttpServletRequest request,
		HttpServletResponse response) throws Exception {

		return new ModelAndView("CustomerPage", "msg","delete() method");

	}

	public ModelAndView update(HttpServletRequest request,
		HttpServletResponse response) throws Exception {

		return new ModelAndView("CustomerPage", "msg","update() method");

	}

	public ModelAndView list(HttpServletRequest request,
		HttpServletResponse response) throws Exception {

		return new ModelAndView("CustomerPage", "msg","list() method");

	}

}
```
```
CustomerController –> /customer/*
/customer/add.htm –> add()
/customer/delete.htm –> delete()
/customer/update.htm –> update()
/customer/list.htm –> list()
```

# 5. ModelAndView
ModelAndView são objetos retornardos para o _Dispatcher Servlet_ por uma controller. Essa classe é um container que carrega informações da View e da Model. O objeto Model representa algum pedaço de informação que pode ser usado pela View para renderizar para o usuário. 

 

# 6. View Resolvers
Geralmente, as controllers retornam para o _DispatcherServlet_ dentro objeto ModelAndView uma string (_Logical View_) representando o objeto real da view (_Physical View Logical_). Esse mapeamento entre o _Logical View_ e o _Physical View Location_ é realizado pelos componentes do tipo _ViewResolver_. Isso posibilita renderizar models no browser sem amarrar a implementação a uma tecnologia de view específica. Alguns dos componentes definidos pelo framework, são explicados a seguir.

![View resolvers](resources/view_resolvers.png)
> **Figura 4** - View resolvers.

## 6.1. InternalResourceViewResolver
Esse componente adiciona as propriedades _prefix_ e _suffix_ à string retornada pela ModelView da controller para retonar a view real.

```Java
@Bean
public ViewResolver internalResourceViewResolver() {
    InternalResourceViewResolver bean = new InternalResourceViewResolver();
    bean.setViewClass(JstlView.class);
    bean.setPrefix("/WEB-INF/view/");
    bean.setSuffix(".jsp");
    return bean;
}
```

```XML
<bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver" >
    <property name="prefix">
       <value>/WEB-INF/jsp/</value>
    </property>
    <property name="suffix">
       <value>.jsp</value>
    </property>
</bean> 
```

## 6.2. ResourceBundleViewResolver
Por padrão, o componente _ResourceBundleViewResolver_ carrega as _view beans_ do arquivo _views.properties_ localizado na raíz do classpath do projeto. Essa localização pode ser sobrescrita  através da propriedade _basename_.

```XML
<bean class="org.springframework.web.servlet.view.ResourceBundleViewResolver">
    <property name="basename" value="spring-views" />
</bean>
```
_Arquivo de configuração do projeto_

```
WelcomePage.(class)=org.springframework.web.servlet.view.JstlView
WelcomePage.url=/WEB-INF/pages/WelcomePage.jsp
```
_spring-views.properties_

Quando um view name _WelcomePage_ é retornado pela controller, o _ResourceBundleViewResolver_ encontra uma chave que começa com _WelcomePage_ no arquivo _spring-views.properties_ e retorna a URL da view correspondente para o _DispatcherServlet_.

## 6.3. XMLViewResolver
O componente XMLViewResolver é usado para resolver o _view name_ com base nas _view beans_ no arquivo XML.

```XML
<bean class="org.springframework.web.servlet.view.XmlViewResolver">
    <property name="location">
        <value>/WEB-INF/spring-views.xml</value>
    </property>
</bean>
```
_Arquivo de configuração do projeto_

```XML
<bean id="WelcomePage" class="org.springframework.web.servlet.view.JstlView">
    <property name="url" value="/WEB-INF/pages/WelcomePage.jsp" />
</bean>
```
_spring-views.xml_

Quando um nome view _WelcomePage_ é retornado pela controller, o _XmlViewResolver_ irá econtrar um bean com id _WelcomePage_ no arquivo _spring-views.xml_ e retornar a URL da view correspondente _/WEB-INF/pages/WelcomPage.jsp_ para o _DispatcherServlet_.


# Referências
* http://www.roseindia.net/spring/internalresourceviewresolver.shtml
* http://javabeat.net/introduction-to-spring-mvc-web-framework-web-tier/
* http://www.baeldung.com/spring-handler-mappings
* http://www.baeldung.com/spring-mvc-view-resolver-tutorial
* http://docs.spring.io/spring/docs/
* https://www.mkyong.com/spring-mvc/spring-mvc-multiactioncontroller-example/
* https://www.mkyong.com/spring-mvc/spring-mvc-parameterizableviewcontroller-example/
* https://www.mkyong.com/spring-mvc/spring-mvc-resourcebundleviewresolver-example/

