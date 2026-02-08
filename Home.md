# Anotações
```
@Controller - Responsável por receber requisições WEB
@ResponseBody - Responsável por responder a requisição no body
@Componente - Diz para o Spring que a classe deve ser gerenciada por ele.
@SpringBootApplicacation - Responsavel por realizar o scan dos pacotes e ver quais classes serão gerenciadas por ele


```
### Configuration
* [@Configuration](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/config/AlgaConfig.java) - É um componente do Spring com objetivo de servir para configuracao dos Beans é usado quando a classe não não é de minha propriedade, quando precisa configurar o ciclo de vida

### Autowired 
* [@Autowired](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/service/AtivacaoClienteService.java)- É responsável por definir onde o spring devera injetar uma dependencia, geralmente isso acontence quando a classe tem mais de um construtor e o spring não sabe onde deve injetar a dependencia, isso pode ser feito em um construtor, atributo de classe 
* [@Autowired(required=false)](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/service/AtivacaoClienteService.java) - Com esse parametro diz que se tiver uma dependencia pode injetar mas caso não tenha ignore 

# Bean
O Spring Context é responsável por fazer a injeção de dependencias, quando inicializamos uma aplicacao Spring oIoC Container começa a instanciar os Beans que ele deve gerenciar, o Bean é o nome dado para objetos gerenciados pelo container do Spring, um Bean pode ser injetado em outros Beans que são gerenciados pelo container do spring, o container de inversão de controle do Spring é representado pela interface chamada aplication-context

# Dependencias
```
Constrói o projeto em formato WEB Spring MVC.

<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```


