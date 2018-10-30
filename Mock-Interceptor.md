## Definition
The Mock interceptor can be used to create a simple response for testing purposes.

## Details
![Mock](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/mock.png)

**Name**: Simple name for your interceptor

**Description**: A simple description for your interceptor

**Life Cycle**: The appropriate life cycle for the interceptor

* Life cycles allowed:
  * Api
  * Plan
  * Resource
  * Operation

## Content: Configuration of the interceptor
**JSON example**:
```json
{
  "body": "{'name': 'Mock Example'}",
  "status": "200"
}
```

**body**: response body

**status**: response http status code