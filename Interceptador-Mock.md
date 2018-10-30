## Definição
O interceptador de Mock pode ser utilizado para criar uma resposta simples para testes.

## Detalhes
![Mock](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/mock.png)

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
  "body": "{'name': 'Mock Example'}",
  "status": "200"
}
```

**body**: corpo da resposta

**status**: código http da resposta