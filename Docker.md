## Azure docker registry
Fees-register docker image can be located by accessing the below link.

```https://portal.azure.com/#@HMCTS.NET/resource/subscriptions/1c4f0704-a29e-403d-b719-b90c34ef14c9/resourceGroups/cnp-acr-rg/providers/Microsoft.ContainerRegistry/registries/hmcts/repository```

## Steps to spin-up fees-register docker image locally

1. az login
2. az acr login --name hmcts set --subscription DCD-CNP-DEV
3. clone the fees-register repo
4. From within the fees-register directory run the below command
   ```
   docker-compose pull fees-api fees-database && docker-compose up -d fees-database fees-api 
    ```