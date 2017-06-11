# Como extender as funcionalidades do Spring MVC

Basicamente o Spring conta com anotações para gerir o mecanismo controlador de um projeto Spring. A anotação [@Controller](http://docs.spring.io/spring-framework/docs/2.5.6/api/org/springframework/stereotype/Controller.html) indica que uma classe é um controlador, combinado a anotações [@RequestMapping](http://docs.spring.io/spring-framework/docs/2.5.6/api/org/springframework/web/bind/annotation/RequestMapping.html) é possível mapear métodos para responderem requisições HTTP, ou mesmo a classe para que seus métodos iniciem o caminho a partir do valor passado na anotação.

As views são automaticamente redirecionadas depois de uma configuração XML feita para dizer onde devem ficar. Quando os métodos dos controladores são requisitados, será retornado a view que o Spring deve usar como resposta, assim ele busca dentro da pasta configurada pela string passada como resposta.

Portanto vamos supor que você queira implementar um TodoController, para um objeto de negócio Todo, no Spring MVC, ficaria assim:

```java
@Controller
public class TodoController {

	@RequestMapping(value = "/add")
	public String adiciona(Todo todo){
	  //... logic

	  // jsp dispatched
	  return "todo_added";
	}

	// .. Another methods
}
```

Na API de servlets do Java tudo isso seria feito manualmente, o que exige muito retrabalho para lidar com o tratamento das requisições.

# Bibliotecas e componentes no Spring 

O [Spring Web MVC](https://mvnrepository.com/artifact/org.springframework/spring-webmvc) conta com algumas dependências como o spring IoC(Um container de injeção de dependências) e spring beans(para gerenciamento dos beans da aplicação). 

Com essas dependências é possível criar componentes na aplicação de acordo com vários escopos. Por exemplo, os controladores anotados com `@Controller`, tal como foi explicado acima, são gerados através do container IoC para gerar um novo objeto Controller por requisição.

Portanto, se quisessemos por exemplo criar um Singleton em uma aplicação spring, bastaria utilizar:

```java
@Scope(value = "singleton")
@Component
public class MySingleton {
    //...
}
```

Dessa forma o IoC saberia que deve existir uma única instancia desse objeto para um IoC ativo. Para usar esse componente na nossa aplicação bastaria usar a anotação `@Autowired`, tal que o seria injetado via construtor ou método setter:


```java
public class TodoController {
    private MySingleton singleton;

    @Autowired
    public TodoController(MySingleton singleton) {
        this.singleton = singleton;
    }

    // Ou dessa forma
    @Autowired
    public void setMySingleton(MySingleton singleton) {
        this.singleton = singleton;
    }

}
```

Existem algumas configurações intermediárias que precisam ser feitas mas não contemplam esse tutorial. Em suma o funcionamento do Spring se dá dessa forma.

# Referências

* https://www.caelum.com.br/apostila-java-web/spring-ioc-e-deploy-da-aplicacao/#13-2-container-de-injecao-de-dependencias
* https://docs.spring.io/spring/docs/current/spring-framework-reference/html/mvc.html
* http://javasampleapproach.com/spring-framework/spring-bean-scope-using-annotation-singleton-prototype-request-session-global-session-application