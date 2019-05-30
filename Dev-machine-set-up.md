## Setting up fees-register on dev machine
After cloning the fees-register from the git repo it should run out of the box.

1. Below gradle command can be used to start the fees-register app.
    ./gradlew bootRun
2. After the service is up and running swagger documentation can be accessed 
    http://localhost:8080/swagger-ui.html
3. From the drop-down select 'fees2-register' for accessing the api.
4. For the usage of the post/put/delete end-points below idam property has to be set.
    auth.idam.client.baseUrl=  