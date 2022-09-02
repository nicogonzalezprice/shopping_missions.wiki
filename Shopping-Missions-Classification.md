## Shopping missions classification

Here, we create multiple ETL to classify our members and check the differences between them. The main first dataset is the resultant of last ETL: shopping missions.

1. **[[Shopping missions classification:](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)](https://pricesmart.domo.com/datacenter/dataflows/7903/graph)** 

First, we extract the account number from the membership_number field: LEFT(Membership_number,10)
![image](https://user-images.githubusercontent.com/107703243/188204101-2c2db1d4-724f-4862-bfb2-d091dcc19a93.png)

Then, types per membership is a function to count how many transactions on each type has each account/card 

![image](https://user-images.githubusercontent.com/107703243/188204145-033b99ff-fafe-43ed-953c-c3e6b647de57.png)

![image](https://user-images.githubusercontent.com/107703243/188204177-08b5ca7c-78ab-44c4-987a-af7b0dce7943.png)

Then we group them by membership and count how many distinct types of transactions each one:

![image](https://user-images.githubusercontent.com/107703243/188204280-881c6f90-61c1-4ca4-9e19-9212b5c7dab0.png)

For instance, the member on row 10 has made 2 types of transactions, Urgent-Item, and proximity:

![image](https://user-images.githubusercontent.com/107703243/188204402-e06035be-aad0-446e-8057-f81179c00438.png)

Then we create three filters to classify each member:
![image](https://user-images.githubusercontent.com/107703243/188204565-ed6c505a-fbf1-4474-968c-48bad946712e.png)

![image](https://user-images.githubusercontent.com/107703243/188204604-a5452cbc-7a31-4b6e-a7a8-f2ae5eafaae7.png)


Then we create a field to recognize each classification, and then we append it all again.

![image](https://user-images.githubusercontent.com/107703243/188204637-eeae682a-2aca-40f6-bf0a-21cf3305ae71.png)

Then we have to bring the membership information to know the fields as a cluster, block_status, country name
![image](https://user-images.githubusercontent.com/107703243/188204725-c48e6327-9317-4579-b226-9dbf65e5016c.png)


We have done the same process to accounts instead of "cards" on the same ETL


## SM_classification+Detail

[https://pricesmart.domo.com/datacenter/dataflows/7962/details](https://pricesmart.domo.com/datacenter/dataflows/7962/details)

This ETL is just a join to see the behavior of members, as know which items, areas, categories, etc  

 

![image](https://user-images.githubusercontent.com/107703243/188209763-7961c0ef-8f72-4dd8-a604-a51e8989760c.png)

## SM_classification+Header

Also, we add the transactions header to know data such as visits, AVG tickets, etc

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0b8cc2af-56ad-445b-9ff5-2d4eddab3f0f/Untitled.png)