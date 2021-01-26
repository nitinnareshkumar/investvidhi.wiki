


# High level plan

## # step1
### high priority- 
* make j2ee based code application ready - fully functional similar to old website except analyse companies and already analyzed functionality.
* make UI agnostic of year , expose rest api which will show last year data.
* filter should be working on last 5 year data
* use home page from previous site so that we can search company and see financial details in new site
* to be analyzed list -- on company details page add a button to add it to "to be analyzed list"
* to be analyzed should be added to menu
* now we can go to to be analyzed list and rate that company - fundamental( 1 to 5) and technical rating (1 to 5) and long text(500 words) to capture our stand on it. On this page there should be an option to add this company to porfolio --> we need to add a page to add new fields for portfolio-- to be decide.

### low priority -
* add a link on company details and profit and balance sheet page so that we can go to old site if we need to see old data


## Step2
* handle tracking of portfolio using quarterly results and technical factors.

## step 3 
tracking returns on the portfolio ,understand that you can add money at any point of time and returns should be adjusted accordingly. use moneycontrol for now.

**first automate the data insertion part - it has to be on click on button.**
if during implementation , any manual work is identified then we need to report and design again.
**decision - **
* we will not hit 3rp website to get data of sales ,profit and eps. These will be taken from profit and loss page.
* we will add 10 years of columns in sales , eps, and profit table along with growth columns
* we will for now concentrate on standalone data.
* all the calculation to calculate various columns of sales ,profit and eps table will be done in the same file which is getting data.
* we will create a page or thymeleaf page to initiate these calls to update data, there will be button for each action and proper response will be displayed in terms of which all companies does not have on 3rd party website.
this technical and fundamental rating along with date of analysis should be displayed on company details page 

* we will continue to use profit_loss,profit_loss_banks , balance_sheet,balance_sheet_banks without any schema changes but we are going to change the logic from delete and insert to always insert new data without impact the existing data.

* we will rewrite new program to update our central search table which is tbl_forsearchonyearlyparameters

**pending**
making all apis exposed to UI , making ui decouple from backend and also there will not be any mention of year on UI pages
consolidate data



