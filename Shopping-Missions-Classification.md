## Shopping missions classification

Here, we create multiple ETL to classify our members and check the differences between them. The main first dataset is the resultant of last ETL: shopping missions.

1. **[[Shopping missions classification:](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)** 

First, we extract the account number from the membership_number field: LEFT(Membership_number,10)
![image](https://user-images.githubusercontent.com/107703243/188204101-2c2db1d4-724f-4862-bfb2-d091dcc19a93.png)

Then, types per membership is a function to count how many transactions on each type has each account/card 

![image](https://user-images.githubusercontent.com/107703243/188204145-033b99ff-fafe-43ed-953c-c3e6b647de57.png)

![image](https://user-images.githubusercontent.com/107703243/188204177-08b5ca7c-78ab-44c4-987a-af7b0dce7943.png)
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