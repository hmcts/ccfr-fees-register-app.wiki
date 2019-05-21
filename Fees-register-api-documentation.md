# **Documentation**
Fees-register API is used for lookup/search for payable fees by different services.
The API also enables the support for new fees creation and managing fees life cycle through front-end.



### Fees-register cnp environment details can be found below:
https://tools.hmcts.net/confluence/display/RP/Fees+and+Pay+Environments


### Fees-register integration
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