## Definição
O interceptador de Access Token é utilizado para verificar se a requisição enviou o Access Token registrado para a Api. Para esse interceptador funcionar de forma correta um Access Token deve ser criado no Heimdall e adicionado a um Plan que está associado a Api.

## Detalhes
![AccessToken](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/access_token.png)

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
  "name": "access_token"
}
```

**location**: em que local o access token será enviado. Valores possíveis: HEADER, QUERY_PARAM

**name**: nome da chave que conterá o access token
