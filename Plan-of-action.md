


# High level plan

## # step1
### high priority- 
make j2ee based code application ready - fully functional similar to old website except analyse companies functionality.
make UI agnostic of year , expose rest api which will show last year data.
use home page from previous site so that we can search company and see financial details in new site

### low priority -add a link on company details and profit and balance sheet page so that we can go to old site if we need to see old data

## Step2
**first automate the data insertion part - it has to be on click on button.**
if during implementation , any manual work is identified then we need to report and design again.
**decision - **
* we will not hit 3rp website to get data of sales ,profit and eps. These will be taken from profit and loss page.
* we will add 10 years of columns in sales , eps, and profit table along with growth columns
* we will for now concentrate on standalone data.
* all the calculation to calculate various columns of sales ,profit and eps table will be done in the same file which is getting data.
* we will create a page or thymeleaf page to initiate these calls to update data, there will be button for each action and proper response will be displayed in terms of which all companies does not have on 3rd party website.

* we will continue to use profit_loss,profit_loss_banks , balance_sheet,balance_sheet_banks without any schema changes but we are going to change the logic from delete and insert to always insert new data without impact the existing data.

* we will rewrite new program to update our central search table which is tbl_forsearchonyearlyparameters

**pending**
making all apis exposed to UI , making ui decouple from backend and also there will not be any mention of year on UI pages
consolidate data



