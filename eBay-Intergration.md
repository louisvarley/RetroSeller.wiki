You can add any number of eBay accounts to RetroSeller for eBay Intergration

RetroSeller will check for any sales on these accounts where the ```Custom SKU`'` has been set to either

- A single ID for a Purchase
- A Comma Delimited list of Purchases sold together

For Example

- ```342``` as a custom SKU is the item being sold has the Purchase ID 342 on RetroSeller
- ```342,345,346``` as a custom SKU if items 342,345,346 were all sold together

eBay intergration will see this and automatically create a sale, when the items have sold, adding in the sale amount, fee amount and maintaining a status. 

eBay sales will be in the ```unpaid``` status while the payment is processing and then ```paid``` when the order is fully paid
the status will then change to ```dispatched``` automatically when the item has been shipped (providing eBay shipping labels were used)