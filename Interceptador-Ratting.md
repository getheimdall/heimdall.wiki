## Definição
O interceptador de Ratting pode ser utilizado para limitar a quantidade de requisições. Se a quantidade de requisições exceder o valor setado nesse interceptador por tempo setado, qualquer requisição extra irá receber uma resposta HTTP 429 indicando limite de requisições.

## Detalhes
![Ratting](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/ratting.png)

**Name**: Um nome simples para seu interceptador

**Description**: Uma descrição simples para seu interceptador

**Life Cycle**: Ciclo de vida do interceptador

* Ciclos de vida permitidos:
  * Api
  * Plan
  * Resource
  * Operation

## Content: Configuração do interceptador
**Exemplo de JSON**:
```json
{
  "calls": 20,
  "interval": "MINUTES"
}
```

**calls**: quantidade de requisições por intervalo de tempo

**interval**: intervalo de tempo, valores permitidos: SECONDS, MINUTES, HOURS