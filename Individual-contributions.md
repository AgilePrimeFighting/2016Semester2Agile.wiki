# Burndown chart

![](http://i533.photobucket.com/albums/ee336/Kaidou_kaoru/BD_zpsz49xce9c.jpg)

# Done tasks - Sprint 1
Tasks | Responsible Person |Status
---| --- | --- 
Set up Tomcat in AWS |Jaturaporn Phromsa-­nga & YuWenYuan |Done
Configure Tomcat in AWS |Jaturaporn Phromsa­-nga| Done 
Set up database |Jixuan Chen & JiaweiZhang |Done 
Create system architecture| TaichenLiu & Mingjun Wu |Done 
Create database architecture | Jixuan Chen & JiaweiZhang | Done
Create class diagram | Jixuan Chen & JiaweiZhang | Done
Setup project skeleton |TaichenLiu & Mingjun Wu |Done 
Deploy application |Taichen Liu & Jaturaporn Phromsa­-nga |Done 
Create response table in DB, with columns responseID, customerID, questionID, answer(this table can be boolean, 1 or 0)| Mingjun Wu & YuWenYuan |Done 
Retrieve question action |Taichen Liu | Done 
Create customer table in DB, as well as the corresponding Java class with annotation; the customer table only needs an auto incremented primary key now. |YuWenYuan |Done
Create back­end framework / page |TaichenLiu |Done 
Save action  & Database update |TaichenLiu |Done


# Done tasks - Sprint 2

Tasks | Responsible Person |Status
---| --- | --- 
   Save responses from the prospect. Create ResponseService.java, with a method saveResponse(int customerID, int questionsID, boolean answer) so that each time the prospect answer questions, the back bean can invoke this method to save this response to the database |TaichenLiu & JiaweiZhang| Done 
   create back bean for the page that displays the questions as well as collecting the results; this bean will be calling the ResponseService.java to save the response in the database|Jixuan Chen & TaichenLiu| Done 
   create corresponding Java class for a response, with standard JPA annotation | TaichenLiu |Done 
   Create front­end framework / page. This will be a page that displays all the questions in sequence, with a wizard­like structure. Meaning, prospects will start with question 1, click submit then be shown question 2 . after the last question the prospect will be shown a thank you page. |TaichenLiu |Done
   Delete a selected question|Jaturaporn Phromsa­-nga|Done
   Edit a content of selected question|TaichenLiu & MingjunWu|Done 
   Add option to define choice for question instead of default as a yes/no question|Jaturaporn Phromsa­-nga|Done
   Create page to view the list of  all responses from all prospects with export function|YuWenYuan |Done

# Done tasks - Sprint 3
Tasks | Responsible Person |Status
---| --- | --- 
Add email address configuration to administrator control panel | TaichenLiu & Mingjun Wu & YuWenYuan |Done
Notification to demand generation team |TaichenLiu| Done 
As an administrator, I need to add new or edit products to the product list |JiaweiZhang |Done 
Add a details capture section to the recommendation form| Jaturaporn Phromsa-­nga |Done 
Apply MYOB branding to prospect Q&A pages | Mingjun Wu & YuWenYuan | Done
As an administrator, I need to view the product list | Jixuan Chen | Done

# Done tasks - Sprint 4
Tasks | Responsible Person |Status
---| --- | --- 
Modify EditQuestion.xhtml to put table for editing weight |JiaweiZhang & TaichenLiu |Done
Modify CreateQuestion.xhtml to put weight table for adding weight |JiaweiZhang| Done 
Modify AnswerQuestionBean.java to accumulate weight when prospects go through the questioning process |Mingjun Wu |Done 
Modify CreateQuestionBean.java to create new weight|  Mingjun Wu |Done 
Modify question table in ViewQuestion.xhtml to add column of all products matches to each question's option to show weight | JiaweiZhang & TaichenLiu | Done
Modify AnswerQuestionBean.java to select product recommendation by using accumulated weight from questioning processes and set different text according to whether a trial of the product recommendation is available | TaichenLiu | Done
Modify EditQuestionBean.java to save modification of weight value |JiaweiZhang & TaichenLiu |Done 
Modify ViewQuestionBean.java to initiate and set value for display weight data in question table in ViewQuestion.Xhtml |JiaweiZhang & TaichenLiu |Done 
Rename AddProduct.xhtml to CreateProduct.xhtml| YuWenYuan |Done 
Add PRODUCT_OVERVIEW column to product table |Taichen Liu | Done 
Creating Weight table in DB, having three columns which are OPTION_ID, PRODUCT_ID and weight value |Taichen Liu |Done
Adding PRODUCT_ID column to and deleting HAS_TRIAL column from Customer table and then modify Customer.java and CustomerService.java|Jaturaporn Phromsa-nga|Done
Modify Product.java, add a corresponding field productOverview to map the PRODUCT_OVERVIEW column in product table |TaichenLiu |Done 
Create RecommendedProductBean.java so that the RecommendedProduct.xhtml has a back bean. |TaichenLiu |Done
Modify EditProduct.xhtml, add a text area for administrator to write product overview in HTML.|TaichenLiu |Done
Modify layout of AnswerQuestion.xhtml|TaichenLiu |Done
Change the CollectCustomerDetails.xhtml so that it does not contain any product recommendation|TaichenLiu |Done
Insert the ID and product name of recommended product and date to the database when customers submit their detail by modifying AnswerQuestionBean.java | Jaturaporn Phromsa­-nga |Done 
Modify ViewQuestion.xhtml to display range table| Jaturaporn Phromsa­-nga |Done 
Create RecommendedProduct.xhtml, so that after the prospect submits their information on the ColletCustomerDetailsPage, they will be redirected to this page and be given the recommended product information| Jixuan Chen | Done
Modify ViewQuestionBean.java to initiate and set value for display in the range table in ViewQuestion.Xhtml | Jaturaporn Phromsa-­nga & YuWenYuan |Done 
Create Weight.java and WeightService.java for Weight table|JiaweiZhang & YuWenYuan |Done 
Modify the CollectCustomerDetails.xhtml to display different text according to whether a trial of the product recommendation is available at the top of the page| Jixuan Chen | Done 
Add function of editing product overview in the CreateProduct.xhtml| Jixuan Chen | Done 
sprint 4 Testing and debug | Jiawei Zhang & Jixuan Chen & Mingjun Wu | Done 

# Done tasks - Sprint 5
Tasks | Responsible Person |Status
---| --- | --- 
create trial company, load data, and create user accounts on MYOB trial site|Taichen Liu |Done
create service to call soap API in order to create a user on MYOB trial site|Taichen Liu |Done
Configuring project dependency in order to read and write soap xml|Taichen Liu |Done
Modify EditProductBean.java to send parameter when preview button is clicked and Modify PreviewRecommendedProductBean.java to receive and set value to display|YuWen Yuan |Done
Create PreviewRecommendedProduct.xhtml and its bean (These could be almost the same as RecommendedProduct)|YuWenYuan &  Taichen Liu|Done
Handle when product recommendation doesn't exist or provided correct recommendation|MingJun Wu|Done
Add PREVIEW button in EditProduct.xhtml|YuWenYuan |Done
Modify EditProductBean.java to provide support for add and remove of video links|YuWen Yuan |Done
Create viewPDFBean.java to review all the pdf files under one product|Jiawei Zhang |Done
Edit wrong title of add Question page| Jaturaporn Phromsa­-nga |Done 
Add function for putting product overview in create edit page| Jaturaporn Phromsa­-nga |Done
Create Pdf table in DB. Having 4 columns which are PDF_ID, PRODUCT_ID, PDF_NAME, and PDF_FILE|Jiawei Zhang |Done
Create Pdf.java class referred to the Pdf table in DB|Jiawei Zhang |Done
Create Video table, having 6 columns, VIDEO_ID, PRODUCT_ID, VIDEO_NAME, Video_URL, VIDEO_DESCRIPTION, and VIDEO_LENGTH| Jaturaporn Phromsa-­nga |Done 
Create Url table, having 4 columns, URL_ID,PRODUCT_ID, URL, and DISPLAY_TEXT|Jixuan Chen | Done
Create Url.java corresponding to Url table|Jixuan Chen | Done
Create Video.java corresponding to Video table| Jaturaporn Phromsa­-nga |Done 
Modify EditProductBean.java to provide support for add and remove of pdf files|Jiawei Zhang |Done
Modify RecommendedProduct.xhtml to put register button to go to collect customer detail page at both top and bottom of the page and having different text whether trial is available for the product| Jaturaporn Phromsa­-nga |Done 
Display of recommendation page to ensure every product can be displayed the page after the prospects answer all the questions|MingJun Wu |Done
Create CollectCustomerDetailBean.java and move function for collecting customer detail from AnswerQuestionBean.java to CollectCustomerDetailBean.java, then Modify CollectCustomerDetail.xhtml regarding the above change. This bean should contain one Customer object, which is similar to how the answer questions bean is done currently | Jaturaporn Phromsa-­nga |Done 
Modify CollectCustomerDetail.xhtml head text to show different text whether trial is available for the product and if the trial is available, add checkbox to lets prospects choose whether they want to try a trial | Jaturaporn Phromsa-­nga |Done 
Modify AnswerQuestionBean.java to link to recommendation product page instead of collect customer detail after recommended product have been chosen| Jaturaporn Phromsa-­nga |Done 
Modify EditProductBean.java to provide support for add and remove of url|Jixuan Chen | Done
Modify RecommendedProductBean.java to initiate and set the different text depending on availability of trial, go to collect customer detail page after the register buttons are clicked| Jaturaporn Phromsa­-nga |Done 
Modify CollectCustomerDetailBean.java to have a method which returns a different string depending on availability of trial, after the submit buttons are clicked and store prospect detail to DB, go to thank you page| Jaturaporn Phromsa­-nga |Done 
Modify CreateProductBean.java to provide support for add and remove of pdf files|Jiawei Zhang |Done
Modify CreateProductBean.java to provide support for add and remove of video links|YuWen Yuan |Done
Modify EditProduct.xhtml to display configuration tools for pdf, video link and URL |JiaweiZhang & Jixuan Chen |Done
Modify CreateProductBean.java to provide support for add and remove of URL |YuWen Yuan |Done
Modify RecommendedProduct.xhtml and RecomendedProductBean.java to display full content of product recommendation page| Jixuan Chen & Mingjun Wu & Taichen Liu|Done
Configure relationship OneToMany for URL, pdf, and videoLink in Product.java |Jiawei Zhang & Jixuan Chen & Taichen Liu|Done
Modify the products data to display the real product information|MingJun Wu |Done
Modify the questions data to display the true questions about the MYOB product|MingJun Wu |Done
Expand collection customer information label|Jiawei Zhang|Done
Highlight the product name in recommended page|Jixuan Chen|Done
Fix recommended product issue|MingJun Wu|Done
Asking about javascript injection|Taichen Liu|Done
Asking about recommendation flow|Taichen Liu|Done