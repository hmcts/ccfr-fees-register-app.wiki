# **Documentation**
Fees-register API is used for lookup/search for payable fees by different services.
The API also enables the support for new fees creation and managing fees life cycle through front-end.



### Fees-register cnp environment details can be found below:
https://tools.hmcts.net/confluence/display/RP/Fees+and+Pay+Environments


### Retrieve fees by reference data:
<table>
<tr><td><b>GET</b></td> <td>/fee</td></tr>
</table>


#### URL Parameters
<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>channel</td> <td>default/online</td><td></td></tr>
<tr><td>event</td> <td>issue</td><td></td></tr>
<tr><td>service</td> <td>civil money claims</td><td></td></tr>
<tr><td>jurisdiction1</td> <td>civil</td><td></td></tr>
<tr><td>jurisdiction2</td> <td>county court</td><td></td></tr>
</table>

### Look-up fees by claim amount:
<table>
<tr><td><b>GET</b></td> <td>/fees/lookup</td></tr>
</table>


#### URL Parameters
<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>channel</td> <td>default/online</td><td></td></tr>
<tr><td>event</td> <td>issue</td><td></td></tr>
<tr><td>service</td> <td>civil money claims</td><td></td></tr>
<tr><td>jurisdiction1</td> <td>civil</td><td></td></tr>
<tr><td>jurisdiction2</td> <td>county court</td><td></td></tr>
<tr><td>amount_or_volume</td> <td>0.01</td><td></td></tr>
</table>


```json
200(OK)
Content-Type: application/json

{
code: "FEE0202",
description: "Civil Court fees - Money Claims - Claim Amount - 0.01 up to 300 GBP",
version: 4,
fee_amount: 35
}
```

### Look-up fees for unspecified amount:
<table>
<tr><td><b>GET</b></td> <td>/fees/lookup-unspecified</td></tr>
</table>

#### URL Parameters
<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>channel</td> <td>default/online</td><td></td></tr>
<tr><td>event</td> <td>issue</td><td></td></tr>
<tr><td>service</td> <td>civil money claims</td><td></td></tr>
<tr><td>jurisdiction1</td> <td>civil</td><td></td></tr>
<tr><td>jurisdiction2</td> <td>county court</td><td></td></tr>
<tr><td>amount_or_volume</td> <td>0.01</td><td></td></tr>
</table>

```json
200(OK)
Content-Type: application/json

{
code: "FEE0001",
description: "Civil Court fees - Money Claims - Claim Amount - Unspecified",
version: 1,
fee_amount: 10000
}
```


### Look-up hearing fee:
<table>
<tr><td><b>GET</b></td> <td>/fees/lookup-unspecified</td></tr>
</table>

#### URL Parameters
<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>channel</td> <td>default/online</td><td></td></tr>
<tr><td>event</td> <td>hearing</td><td></td></tr>
<tr><td>service</td> <td>civil money claims</td><td></td></tr>
<tr><td>jurisdiction1</td> <td>civil</td><td></td></tr>
<tr><td>jurisdiction2</td> <td>county court</td><td></td></tr>
<tr><td>amount_or_volume</td> <td>0.01</td><td></td></tr>
</table>

```json
200(OK)
Content-Type: application/json

{
code: "FEE0221",
description: "Hearing fee: Small claims case (does not exceed £300)",
version: 4,
fee_amount: 25
}
```