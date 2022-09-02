Welcome to the shopping_missions wiki!
Datasets used:

The main dataset that we used is PROD_pos_transaction_detail, and we added ITEM_MASTER_COMPLETE to bring the categories of each item.

![image](https://user-images.githubusercontent.com/107703243/188203333-f203155c-5726-40a5-b828-63a8786d870d.png)


**TRIM_L3**:  Trim is a function to delete the white spaces on L1, L2, L3 column

Categories: 

To take the categories by which we are going to be guided, we take the column "L3", and if it is not assigned, we take the column "L2", if L2 it is not assigned, then L1, and if not, “Category name EN”, and if it is null too, we will filter this products from Detail dataset

![image](https://user-images.githubusercontent.com/107703243/188203532-311f0a5c-2b31-4b81-bb66-13351e588de6.png)


### Grouping by transactions

We group by transaction and count the different categories per transaction.

![image](https://user-images.githubusercontent.com/107703243/188203563-71867bca-9f85-4b35-b0de-48f651520c27.png)

### Naming mission:

Is a function to take the number of different categories and name on each case 

![image](https://user-images.githubusercontent.com/107703243/188203607-e3287d33-9491-45e6-a135-7012c8628d7d.png)

Having the transactions categorized by “Shop_mission”, we simply add 3 datasets: “PROD_pos_transactions_header”, to have more detail on memberships, total cost, club code, etc.
"DICT_club_and_country_names", to be able to group later by country

![image](https://user-images.githubusercontent.com/107703243/188203675-4bd9f133-f155-4118-b937-9d89c00d682a.png)

**TRIM Membership:** delete the white spaces on Membership field in case exists.

**Filter Membership Null**: Filter the rows that dont have any value on Membership field (this delete the transactions on coffee shop for instance)

**PROD_pos_transaction_header:** this is a datasets that allow us to know if the transaction is online (code 61), for this we used the function is online_order:

 

**is_online_order**: 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3a68bf53-f78b-4ca3-b2e5-f2febc2f22b4/Untitled.png)

 

Finally, we replicated the same ETL 2 times more but we changed the date filteron each one, so we have 3 datasets: Shopping missions pre covid, Shopping_missions_covid, and then Shopping missions post covid and create a new one called Shopping_missions. 

 We have to do this because the datasets are too large to run just once time

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6bbbd9dd-2fd6-4179-8e48-ec9e31f3c69e/Untitled.png)