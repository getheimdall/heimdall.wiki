## Definição
O interceptador de Client Id é utilizado para verificar se a requisição enviou o Client Id registrado para a Api. Para esse interceptador funcionar de forma correta um App deve ser criado no Heimdall e adicionado a um Plan que está associado a Api.

## Detalhes
![ClientId](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/client_id.png)

**Name**: Um nome simples para seu interceptador

**Description**: Uma descrição simples para seu interceptador

**Life Cycle**: Ciclo de vida do interceptador

* Ciclos de vida permitidos:
  * Api
  * Resource
  * Operation

## Content: Configuração do interceptador
**Exemplo de JSON**:
```json
{
  "location": "HEADER",
  "name": "client_id"
}
```

**location**: em que local o client id será enviado. Valores possíveis: HEADER, QUERY_PARAM

**name**: nome da chave que conterá o client id
