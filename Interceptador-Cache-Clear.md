## Definição
Quando se utiliza o [[Interceptador Cache]] o usuário pode querer forçar a limpeza do cache, para isso pode ser utilizado o interceptador de Cache Clear. Ao informar o nome do cache utilzado na criação do [[Interceptador Cache]] qualquer cache criado com esse nome será deletado.

## Detalhes
![Cache Clear](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/cache_clear.png)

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
  "cache": "cache-name"
}
```

**cache**: nome do cache que quer deletar