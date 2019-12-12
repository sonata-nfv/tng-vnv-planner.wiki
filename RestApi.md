API Reference: 
* [tng-doc](https://sonata-nfv.github.io/tng-doc/?urls.primaryName=5GTANGO%20V%26V%20Planner%20API%20v1)
* [swagger.json](https://github.com/sonata-nfv/tng-vnv-planner/blob/master/doc/swagger.json)

Swagger UI URL:
http://server:port/swagger-ui.html

VnV Planner exposes operations related with:
* new package (Test/Service) uploaded notification
* test-plan executions
* test-set (group of test-plans) executions
* optional parameters in test-plan-controller operations:
    * executionHost
    * spName
    * policyId

![Planner Swagger](images/planner-swagger.png)

#### Package Operations

![Planner Swagger Package](images/planner-swagger-package.png)

#### Test-Plan Operations

![Planner Swagger Test-Plan](images/planner-swagger-test-plan.png)

##### Optional Parameters example 
![Planner Swagger Test-Plan](images/planner-optional-parameters-example.png)

#### Test-Set Operations

![Planner Swagger Test-Set](images/planner-swagger-test-set.png)