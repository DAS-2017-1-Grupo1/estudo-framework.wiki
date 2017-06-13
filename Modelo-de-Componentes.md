# 1. Core Components

O Spring MVC define os seguintes componentes principais:

![Principais Componentes do Spring MVC](resources/core_components.jpg)
> **Figura 1** - Core Components do Spring MVC.

# 2. Dispatcher Servlet

Qualquer que seja a requisição do cliente (URL) ele intercepta antes de passar o Objeto de Requisição para a Controller. O arquivo de configuração _Web Configuration_ possui a definição de como o Servlet deve ser invocado para as requisições.

Segue um exemplo do arquivo _web.xml_ para invocar o Servlet:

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

# 3. Handler Mappings
![Handler Mappings](resources/handler_mappings.png)
> **Figura 2** - Handler Mappings.


# 4. Controllers

Controllers são componentes chamados pelo _Dispatcher Servlet_ para executar alguma lógica de negócio. O Spring MVC provê uma variedade de componentes controllers, cada qual para um propósito específico. Todos eles implementam a interface Controller.

![Componentes Controller](resources/controller_components.png)
> **Figura 3** - Controller components.

# 5. ModelAndView
ModelAndView são objetos retornardos para o _Dispatcher Servlet_ por uma controller. Essa classe é um container que carrega informações da View e da Model. O objeto Model representa algum pedaço de informação que pode ser usado pela View para renderizar para o usuário. 

 

# 6. View Resolvers
![View resolvers](resources/view_resolvers.png)
> **Figura 4** - View resolvers.

