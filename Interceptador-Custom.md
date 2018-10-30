## Definição
O interceptador Custom permite que o usuário crie um trecho de código Groovy com sua lógica de negócios. Esse interceptador tem acesso a um objeto do tipo Helper, especificado pela [Heimdall Middleware Spec](https://github.com/getheimdall/heimdall-middleware-spec)

## Detalhes
![Custom](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/custom.png)

**Name**: Um nome simples para seu interceptador

**Description**: Uma descrição simples para seu interceptador

**Life Cycle**: Ciclo de vida do interceptador

* Ciclos de vida permitidos:
  * Api
  * Plan
  * Resource
  * Operation

## Content: Configuração do interceptador

O conteúdo desse interceptador pode ser qualquer trecho de código Groovy.
