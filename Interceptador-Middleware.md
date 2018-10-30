## Definição
O interceptador Middleware é uma versão mais poderosa do [[Custom|Interceptador Custom]]. Uma explicação mais extensa do que é, como e quando utilizar um Middleware pode ser encontrada [[aqui|Middleware pt_BR]].

## Detalhes
![Middleware](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/middleware.png)

**Name**: Um nome simples para seu interceptador

**Description**: Uma descrição simples para seu interceptador

**Life Cycle**: Ciclo de vida do interceptador

* Ciclos de vida permitidos:
  * Api
  * Plan
  * Resource
  * Operation

## Content: Configuração do interceptador

O caminho completo para a classe que deve executar quando o interceptador é chamado.

Exemplo:

Para a classe `MiddlewareGET.java` que está no pacote `org.company`, o conteúdo do interceptador deve ser:

```java
org.company.MiddlewareGET
```