# Anotações
```
@Controller - Responsável por receber requisições WEB
@ResponseBody - Responsável por responder a requisição no body
@Componente - Diz para o Spring que a classe deve ser gerenciada por ele.
@SpringBootApplicacation - Responsavel por realizar o scan dos pacotes e ver quais classes serão gerenciadas por ele
```
# Bean
O Spring Context é responsável por fazer a injeção de dependencias, quando inicializamos uma aplicaao Srpimg oIoC Container começa a instanciar os Beans que ele deve gerenciar, o Bean é o nome dado para objetos gerenciados pelo container do Spring, um Bean pode ser injetado em outros Beans que são gerenciados pelo container do spring, o container de inversão de controle do Spring é representado pela interface chamada aplication-context

# Dependencias
```
Constrói o projeto em formato WEB Spring MVC.

<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```


