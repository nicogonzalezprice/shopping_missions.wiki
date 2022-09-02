Welcome to the shopping_missions wiki!
Datasets used:

The main dataset that we used is PROD_pos_transaction_detail, and we added ITEM_MASTER_COMPLETE to bring the categories of each item.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/87025c49-5364-4640-9932-36010124e7a0/Untitled.png)

**TRIM_L3**:  Trim is a function to delete the white spaces on L1, L2, L3 column

Categories: 

To take the categories by which we are going to be guided, we take the column "L3", and if it is not assigned, we take the column "L2", if L2 it is not assigned, then L1, and if not, “Category name EN”, and if it is null too, we will filter this products from Detail dataset

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b3384e0a-47ea-4ed0-bff7-e491362f8891/Untitled.png)

### Grouping by transactions

We group by transaction and count the different categories per transaction.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a2538cd2-5525-429d-a9f9-2d4c0c61a14a/Untitled.png)

### Naming mission:

Is a function to take the number of different categories and name on each case 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f0cea758-fdf1-4881-a8a4-e342621842e0/Untitled.png)

Having the transactions categorized by “Shop_mission”, we simply add 3 datasets: “PROD_pos_transactions_header”, to have more detail on memberships, total cost, club code, etc.
"DICT_club_and_country_names", to be able to group later by country

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/463a8dbe-1d7c-4e0b-ba3f-4639573b62e9/Untitled.png)

**TRIM Membership:** delete the white spaces on Membership field in case exists.

**Filter Membership Null**: Filter the rows that dont have any value on Membership field (this delete the transactions on coffee shop for instance)

**PROD_pos_transaction_header:** this is a datasets that allow us to know if the transaction is online (code 61), for this we used the function is online_order:

 

**is_online_order**: 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3a68bf53-f78b-4ca3-b2e5-f2febc2f22b4/Untitled.png)

 

Finally, we replicated the same ETL 2 times more but we changed the date filteron each one, so we have 3 datasets: Shopping missions pre covid, Shopping_missions_covid, and then Shopping missions post covid and create a new one called Shopping_missions. 

 We have to do this because the datasets are too large to run just once time

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6bbbd9dd-2fd6-4179-8e48-ec9e31f3c69e/Untitled.png)