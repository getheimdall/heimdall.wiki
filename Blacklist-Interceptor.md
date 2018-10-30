## Definition
The Blacklist interceptor can be used block a list of ip's to access any Api, Plan, Resource or Operation. When the ip that originated the request is in the blacklist the request will be blocked and a response with the Http status 401 UNAUTHORIZED will be sent back.

## Details
![Blacklist](https://github.com/marceloaguiarr/heimdallwiki/blob/master/assets/img/interceptors/blacklist.png)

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
  "ips": [
    "127.0.0.0",
    "127.0.0.1"
  ]
}
```

**ips**: list of ips that should be blocked