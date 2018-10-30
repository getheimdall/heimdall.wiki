## Definição
O interceptador de Whitelist pode ser utilizado para liberar o acesso de uma lista de ip's a qualquer Api, Plan, Resource ou Operation. Quando o ip que originou a requisição não está na whitelist a requisição será bloqueada e uma resposta com o código HTTP 401 UNAUTHORIZED será enviada.

## Detalhes
![Whitelist](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/whitelist.png)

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
  "ips": [
    "127.0.0.0",
    "127.0.0.1"
  ]
}
```

**ips**: lista dos ips que devem ser permitidos