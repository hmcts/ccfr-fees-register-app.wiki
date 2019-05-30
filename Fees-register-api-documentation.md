# **Documentation**
Fees-register API is used for lookup/search for payable fees by different services.
The API also enables the support for new fees creation and managing fees life cycle through front-end.

The roles for Fee-register users.
1. freg-admin : The user with this role can create fee or feeVersion and submit for approval
2. freg-approver : The user with role can approve a draft fee.


### Fees-register high level design 
https://tools.hmcts.net/confluence/display/RP/Fees+Register

### Fees-register cnp environment details can be found below:
https://tools.hmcts.net/confluence/display/RP/Fees+and+Pay+Environments

### Setting up fees-register on dev machine
After cloning the fees-register from the git repo it should run out of the box.

1. Below gradle command can be used to start the fees-register app.
    ./gradlew bootRun
2. After the service is up and running swagger documentation can be accessed 
    http://localhost:8080/swagger-ui.html
3. From the drop-down select 'fees2-register' for accessing the api.
4. For the usage of the post/put/delete end-points below idam property has to be set.
    auth.idam.client.baseUrl=      


### Docker
Fees-register docker image can be located by accessing the below link.

https://portal.azure.com/#@HMCTS.NET/resource/subscriptions/1c4f0704-a29e-403d-b719-b90c34ef14c9/resourceGroups/cnp-acr-rg/providers/Microsoft.ContainerRegistry/registries/hmcts/repository

#### Steps to spin-up fees-register docker image locally

1. az login
2. az acr login --name hmcts set --subscription DCD-CNP-DEV
3. clone the fees-register repo
4. From within the fees-register directory run the below command
   ```
   docker-compose pull fees-api fees-database && docker-compose up -d fees-database fees-api 
    ```

### Fees-register integration by the other services and components
Below the sample code snippet showing fees-register integration using Feign client

Here the client is invoking /fees end-point to retrieve all fees. Map the end-point response into the dto respectively.

```
    ....
    
    @FeignClient(name = "fees-register-client", url = "${fees.register.url}")
    public interface FeesRegisterClient {
        Logger LOG = getLogger(FeesRegisterClient.class);
    
        @GetMapping(value = "/fees-register/fees")
        List<Fee2Dto> getFeesData();
        
    ....    
```

The other rest end-points can be invoked similarly with the required details.


#### Link to Fee-register confluence page.
How to search for different fees and usage of the different end-points can be found below.
https://tools.hmcts.net/confluence/display/RP/FeesRegister+New+API+Changes

