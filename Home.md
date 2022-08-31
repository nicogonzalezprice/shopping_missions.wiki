Welcome to the shopping_missions wiki!
# Technical Documentation Shopping missions

Datasets used:

The main dataset that we used is PROD_pos_transaction_detail, and we added ITEM_MASTER_COMPLETE to bring the categories of each item.

**TRIM_L3**:  Trim is a function to delete the white spaces on L1, L2, L3 column

Categories: 

To take the categories by which we are going to be guided, we take the column "L3", and if it is not assigned, we take the column "L2", if L2 it is not assigned, then L1, and if not, “Category name EN”, and if it is null too, we will filter this products from Detail dataset

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b3384e0a-47ea-4ed0-bff7-e491362f8891/Untitled.png)

### Grouping by transactions

We group by transaction and count the different categories per transaction.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2705acfc-827e-4bfc-b8b1-42dfac51a03d/Untitled.png)

Having the transactions categorized by “Shop_mission”, we simply add 3 datasets: “PROD_pos_transactions_header”, to have more detail on memberships, total cost, club code, etc.
"DICT_club_and_country_names", to be able to group later by country
And finally “PROD_pos_transaciton_header” to identify if the transaction is online or not.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/463a8dbe-1d7c-4e0b-ba3f-4639573b62e9/Untitled.png)

With all this information compiled into the output-dataset: “**Shopping_missions**” where we are going to do all the analysis building a [[dashboard](https://pricesmart.domo.com/page/1623831331)](https://pricesmart.domo.com/page/1623831331) for it.