## Shopping missions classification

Here, we create multiple ETL to classify our members and check the differences between them. The main first dataset is the resultant of last ETL: shopping missions.

1. **[[Shopping missions classification:](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)** 

First, we extract the account number from the membership_number field: LEFT(Membership_number,10)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d25686c-eb27-4c2c-a433-c4894b309875/Untitled.png)

Then, types per membership is a function to count how many transactions on each type has each account/card 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eb816b08-4f76-4bff-9dd6-efdd8f83eb05/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2f5ce091-a117-4d9e-8185-ace940c85248/Untitled.png)

Then we group them by membership and count how many distinct types of transactions each one:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d61fd5b9-de3b-4b6d-9908-25787d6f6d20/Untitled.png)

For instance the member on row 10 have made 2 types of transactions, Urgent-Item and proximity:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0757790a-da16-4cb3-bf58-fa9e4fe5c654/Untitled.png)

Then we create three filters to classify each member:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b4459c34-4455-4f46-a110-86496d71e473/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d31bba84-d870-40e9-b34a-8701bd0703cc/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e88cff8e-ee67-4862-b06a-3848896c85d2/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ea6b91ef-ba5f-401d-b0e0-b163d7fa3865/Untitled.png)

Then we create a field to recognize each classification, and then we append it all again.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1420a34c-dd6f-43fa-894d-92952c8599d3/Untitled.png)

Then we have to bring the membership information to know the fields as a cluster, block_status, country name