# 1. Core Components

O Spring MVC define os seguintes componentes principais:

![Principais Componentes do Spring MVC](resources/core_components.jpg)
> **Figura 1** - Core Components do Spring MVC.

# 2. Dispatcher Servlet

O _Dispatcher Servlet__ é representado pela classe org.springframework.web.servlet.DispatcherServlet. Qualquer que seja a requisição do cliente (URL) ele intercepta antes de passar o Objeto de Requisição para a Controller. O arquivo de configuração _Web Configuration_ possui a definição de como o Servlet deve ser invocado para as requisições.

Segue um exemplo do arquivo _web.xml_ para invocar o Servlet:

`<?xml version='1.0' encoding='UTF-8'?>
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

</web-app>`

