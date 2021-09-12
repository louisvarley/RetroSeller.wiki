You can add any number of eBay accounts to RetroSeller for eBay Intergration

RetroSeller will check for any sales on these accounts where the ```Custom SKU`'` has been set to either

- A single ID for a Purchase
- A Comma Delimited list of Purchases sold together
- A Code from a Purchase Group

For Example

- ```342``` as a custom SKU is the item being sold has the Purchase ID 342 on RetroSeller
- ```342,345,346``` as a custom SKU if items 342,345,346 were all sold together
- ```342a7be2524b``` as a custom SKU as a code from a purchase group

eBay intergration will see this and automatically create a sale, when the items have sold, adding in the sale amount, fee amount and maintaining a status. 

eBay sales will be in the ```unpaid``` status while the payment is processing and then ```paid``` when the order is fully paid
the status will then change to ```dispatched``` automatically when the item has been shipped (providing eBay shipping labels were used)

**If the ebay Item has a quantity for sale of 1**

RetroSeller will find the relevent purchase/s by either the single, mulitple or purchase group and add them all to the sale

**If the ebay Item has a quantity for sale greater than 1**

RetroSeller will take the number sold in the sale, and loop through all purchases in the multiple or purchase group, looking for purchases which do not have a sale assigned to them, and will add until all sold quantity has been fulfilled. 
