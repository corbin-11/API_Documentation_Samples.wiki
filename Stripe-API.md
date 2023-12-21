# Getting started

## How to List All Customers

### Summary
This guide will help you to execute the operation to list all customers in the Stripe API. 

### Prerequisites
You will need to have connected to Stripe's API via the following URL: https://stripe.com/docs/api
In addition, you will need to have a platform for working on the API. We recommend Postman for this task.
If you are using Postman, you will need to have created a workspace and selected the environment for Stripe API.

### Steps

1. Enter the following endpoint: {{baseUrl}}/v1/customers

![Endpoint](https://github.com/corbin-11/API_Documentation_Samples/blob/main/Endpoint.png)

2. Click on SEND (no parameters are needed for this GET operation)

![Send](https://github.com/corbin-11/API_Documentation_Samples/blob/main/Send.png)

3. View the results in the Body of the response

![Response](https://github.com/corbin-11/API_Documentation_Samples/blob/main/Response.png)

4. Make sure the Status of the response indicates OK

![Status](https://github.com/corbin-11/API_Documentation_Samples/blob/main/Status.png)

5. Scroll to locate each user "id"

![id](https://github.com/corbin-11/API_Documentation_Samples/blob/main/id.png)

### Result
You will see in the Body of the response a schema of code listing all customers. 
You can choose whichever coding format (e.g. JSON, XML) you wish for viewing. 
You can scroll and locate individual customer accounts via their "id". 

### Example
If you have correctly performed the GET operation, your results should like this: 

![Body](https://github.com/corbin-11/API_Documentation_Samples/blob/main/Body.png)


