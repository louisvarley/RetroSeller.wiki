There are a number of useful reports in Retroseller
Each of these reports will download an excel spreadsheet

### Account Statement

This report contains a list of decending transactions which make up an account balance. 

Column A : the Date of the transaction
Column B : the type of transaction (Listed below)
Column C : Description
Column D : Amount In or Out 
Column E : Your rolling balance

The last entry on the report will be your current balance

The following transaction types can appear on a report. Generally a ```PAY_IN``` is debit and ```PAY_OUT``` is a credit

- ```PROFIT_PAY_OUT``` This is when an item is sold, and this is the profit you made (as a share)
- ```EXPENSE_PAY_OUT``` This is when an item is sold, and this is your expenses being paid back
- ```BUYOUT_PAY_OUT``` This is when another account bought out an item and your expenses are paid back
- ```BUYOUT_PAY_IN``` This is when you bought out an item, and are paying expenses to other accounts from your balance

### Under Valued Report

The Under Valued Report is designed to flag any purchases which are close or likley to make a loss or a low profit. either due to over spend or low valuation. It does calcuations which include if the purchase was sold on eBay and how the fees effect the profit. 

Column A : the type (Listed below)
Column B : The Purchase ID
Column C : Purchase Name
Column D : Current Spend (All account spends)
Column E : eBay Fees (estimated if sold on eBay)
Column E : Profit / Loss
Column E : eBay Profit / Loss (estimated if sold on ebay)


- ```LOSS``` If this item is sold, at it's current valuation, you will make a loss
- ```LOW_PROFIT``` If this item is sold, at it's current valuation you will make a low profit (based on percentage set in settings)
- ```EBAY_LOSS``` If this item is sold on eBay, you will make a loss
- ```EBAY_LOW_PROFIT``` If this item is sold on eBay, you will make a low profit (based on percentage set in settings)

Anything flagged as ```LOSS``` or ```LOW_PROFIT``` should be assumed to also be an ebay loss / low profit. It will only come up on the report once. 
It is wise to check the valuation for these items are correct and use this report to judge where to sell / if to sell 