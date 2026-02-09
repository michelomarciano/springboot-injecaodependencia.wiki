# Anotações
```
@Controller - Responsável por receber requisições WEB
@ResponseBody - Responsável por responder a requisição no body
@Componente - Diz para o Spring que a classe deve ser gerenciada por ele.
@SpringBootApplicacation - Responsavel por realizar o scan dos pacotes e ver quais classes serão gerenciadas por ele


```
### Primary
* [@Primary](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/notificacao/NotificadorSMS.java) Quando existem múltiplos beans do mesmo tipo, o Spring não sabe qual deve injetar, gerando uma ambiguidade.
Para resolver isso, precisamos indicar ao Spring qual bean deve ter prioridade, e isso pode ser feito usando a anotação @Primary.

### Qualifier
* [@Qualifier](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/service/AtivacaoClienteService.java)
Use @Qualifier quando houver mais de um bean do mesmo tipo no contexto do Spring e você precisar escolher explicitamente qual bean deve ser injetado em um ponto específico.

### Criando Anotação
* [Anotacao](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/notificacao/TipoDoNotificador.java) - ë possivel criar sua propria anotação dentro do Spring

### Configuration
* [@Configuration](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/config/AlgaConfig.java) - É um componente do Spring cujo objetivo é configurar a criação e o comportamento dos beans.
Ele é utilizado principalmente quando a classe não é de nossa propriedade ou quando precisamos controlar o ciclo de vida do bean, como inicialização e destruição.

### Autowired 
* [@Autowired](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/service/AtivacaoClienteService.java)- É responsável por definir como e onde o Spring deve injetar uma dependência.Geralmente é utilizado quando a classe possui mais de um construtor, e o Spring não consegue determinar automaticamente qual deve ser usado para a injeção. A injeção pode ser feita por construtor ou diretamente em um atributo da classe
* [@Autowired(required=false)](https://github.com/michelomarciano/springboot-injecaodependencia/blob/main/src/main/java/br/com/springboot/injecaodependencia/service/AtivacaoClienteService.java) - Esse parâmetro indica que, caso a dependência exista, ela deve ser injetada; caso contrário, a injeção será ignorada, sem gerar erro.

# Bean
O Spring Context é responsável por realizar a injeção de dependências. Quando uma aplicação Spring é inicializada, o IoC Container começa a instanciar e gerenciar os beans da aplicação. Bean é o nome dado aos objetos que são criandos e gerenciados pelo container do Spring. Esses beans podem ser injetados em outros beans, desde que todos estejam sob o gerenciamento do container. O container de Inversão de Controle do Spring é representado principalmente pela interface ApplicationContext.

# Dependencias
```
Constrói o projeto em formato WEB Spring MVC.

<dependency>
   <groupId>org.springframework.boot</groupId>
   <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```


