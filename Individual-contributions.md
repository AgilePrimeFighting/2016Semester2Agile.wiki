# sprint 1
Tasks | Responsible Person |Status
---| --- | --- 
Set up Tomcat in AWS |Jaturaporn Phromsa­nga &YuWenYuan |Done
Configure tomcat in AWS |Jaturapor Phromsa­nga| Done 
Set up database |Jixuan Chen & JiaweiZhang |Done 
Create system architecture| TaichenLiu & Mingjun Wu |Done 
Create database architecture | Jixuan Chen & JiaweiZhang | Done
Create class diagram | Jixuan Chen & JiaweiZhang | Done
Setup project skeleton |TaichenLiu & Mingjun Wu |Done 
Deploy application |Taichen Liu & Jaturaporn Phromsa­nga |Done 
Create repsonse table in DB, with columns responseID, customerID, questionID, answer(this table can be boolean, 1 or 0)| Mingjun Wu & YuWenYuan |Done 
Retrieve question action |Taichen Liu | Done 
Create customer table in DB, as well as the corresponding java class with annotation, the customer table only need an auto incremented primary key now. |YuWenYuan |Done
Create back­end framework / page |TaichenLiu |Done 
Save action  & Database update |TaichenLiu |Done


# sprint 2

Tasks | Responsible Person |Status
---| --- | --- 
Save responses from the prospect. Create ResponseService.java, with a method saveResponse(int customerID, int questionsID, boolean answer) so that each time the prospect answer questions, the back bean can invoke this method to save this response to the database |TaichenLiu & JiaweiZhang| Done 
create back bean for the page that displays the questions as well as collecting the results; this bean will be calling the ResponseService.java to save the response in the database|Jixuan Chen & TaichenLiu| Done 
  create corresponding Java class for response, with standard JPA annotation | TaichenLiu |Done 
  As an administrator i need to delete a question because i no longer require it. | YuWenYuan & TaichenLiu| Done 
  As a prospect i am presented with the question and answer format so i can provide my response | Jaturapor Phromsa­nga & TaichenLiu | Done 
  create front­end framework / page. This will be a page that display all the questions in sequence, with a wizard­like structure. Meaning, prospects will start with question 1, click submit then be shown question 2 . after the last question the prospect will be shown a thank you page. |TaichenLiu |Done 
  As an administrator i need to edit a question so i can correct errors |TaichenLiu & MingjunWu |Done 
As an admin i need to add new or edit products to the product list | JiaweiZhang  &  Jixuan Chen | Done
As an admin i need to view the product list. | Jixuan Chen & JiaweiZhang | Done
As a prospect i need to be able to move back to previous questions to change my response | Jixuan Chen & JiaweiZhang | Done
Create viewPDFBean.java to review all the pdf files under one product.|JiaweiZhang|Done
Create PDFService to implement upload and download function. Jason: This task might not be necessary. If the entity product is changed to include relationship with PDF, then the saving and updating of PDF records in the data base can be done by calling productService.|JiaweiZhang|Done
Create Pdf table in DB. Having 4 columns which are PDF_ID, PRODUCT_ID, PDF_NAME and PDF_FILE.|JiaweiZhang|Done
Create Pdf.java class referred to the Pdf table in DB.|JiaweiZhang|Done
Modify EditProductBean.java to provide support for add and remove of pdf files|JiaweiZhang|Done
Modify CreateProductBean.java to provide support for add and remove of pdf files|JiaweiZhang|Done
Confiure relationship OneToMany for pdf|JiaweiZhang|Done
Modify EditProduct.xhtml to display configuration tools for pdf, video link and url ( Finish the pdf part , Jack)|JiaweiZhang|Done

# sprint 3
Tasks | Responsible Person |Status
---| --- | --- 
Add email address configuration to administrator control panel | TaichenLiu & Mingjun Wu & YuWenYuan |Done
Notification to demand generation team |TaichenLiu| Done 
As an admin i need to add new or edit products to the product list |JiaweiZhang |Done 
Add a details capture section to the recommendation form| Jaturaporn Phromsa­nga |Done 
Apply MYOB branding to prospect Q&A pages | Mingjun Wu & YuWenYuan | Done
As an admin i need to view the product list | Jixuan Chen | Done

# sprint 4
Tasks | Responsible Person |Status
---| --- | --- 
Modify EditQuestion.xhtml to put table for editing weight |JiaweiZhang & TaichenLiu |Done
Modify CreateQuestion.xhtml to put weight table for adding weight |JiaweiZhang| Done 
Modify AnswerQuestionBean.java to accumulate weight when prospects go through the questioning process |Mingjun Wu |Done 
Modify CreateQuestionBean.java to create new weight|  Mingjun Wu |Done 
Modify question table in ViewQuestion.xhtml to add culumn of all products match to each question's option to show weight | JiaweiZhang & TaichenLiu | Done
Modify AnswerQuestionBean.java to select product recommendation by using accumulated weight from questioning processes and set different text according to whether a trial of the product recommendation is available | TaichenLiu | Done
Modify EditQuestionBean.java to save modification of weight value |JiaweiZhang & TaichenLiu |Done 
Modify ViewQuestionBean.java to initiate and set value for display weight data in question table in ViewQuestion.xhtml |JiaweiZhang & TaichenLiu |Done 
Rename AddProduct.xhtml tao CreateProduct.xhtml| YuWenYuan |Done 
Add PRODUCT_OVERVIEW column to product table |Taichen Liu | Done 
Creating Weight table in DB, having 3 columns which are OPTION_ID, PRODUCT_ID and weight value |Taichen Liu |Done
Modify Product.java, add a corresponding field productOverview to map the PRODUCT_OVERVIEW column in product table |TaichenLiu |Done 
Create RecommendedProductBean.java so that the RecommendedProduct.xhtml has a back bean. |TaichenLiu |Done
Modify EditProduct.xhtml, add a text area for administrator to write product overview in html.|TaichenLiu |Done
modify layout of AnswerQuestion.xhtml|TaichenLiu |Done
Change the CollectCustomerDetails.xhtml so that it does not contain any product recommendation|TaichenLiu |Done
Insert the ID, has_trial and product name of recommended product and date to the database when customers submit their detail by modifying AnswerQuestionBean.java | Jaturaporn Phromsa­nga |Done 
Modify ViewQuestion.xhtml to display range table| Jaturaporn Phromsa­nga |Done 
Create RecommendedProduct.xhtml, so that after the prospect submit their information on the ColletCustomerDetailsPage, they will be redirected to this page and be given the reommended product information| Jixuan Chen | Done
Modify ViewQuestionBean.java to initiate and set value for display in range table in ViewQuestion.xhtml | Jaturaporn Phromsa­nga & YuWenYuan |Done 
Create Weight.java and WeightService.java for Weight table|JiaweiZhang & YuWenYuan |Done 
Modify the CollectCustomerDetails.xhtml to display different text according to whether a trial of the product recommendation is available at the top of the page| Jixuan Chen | Done

# sprint 5
Tasks | Responsible Person |Status
---| --- | --- 
create trial company, load data, and create user accounts on MYOB trial site|Taichen Liu |Done
create service to call soap api in order to create an user on MYOB trial site|Taichen Liu |Done
Configuring project dependency in order to read and write soap xml|Taichen Liu |Done
Modify EditProductBean.java to send parameter when preview button is clicked and Modify PreviewRecommendedProductBean.java to receive and set value to display|YuWenYuan |Done
Create PreviewRecommendedProduct.xhtml and its bean (These could be almost the same as RecommendedProduct)|YuWenYuan |Done
Add PREVIEW buttton in EditProduct.xhtml|YuWenYuan |Done
Modify EditProductBean.java to provide support for add and remove of video links|YuWenYuan |Done
Create viewPDFBean.java to review all the pdf files under one product|JiaweiZhang |Done
Wrong title of add Question page| Jaturaporn Phromsa­nga |Done 
Product Overview| Jaturaporn Phromsa­nga |Done
Create Pdf table in DB. Having 4 columns which are PDF_ID, PRODUCT_ID, PDF_NAME and PDF_FILE|JiaweiZhang |Done
Create Pdf.java class referred to the Pdf table in DB|JiaweiZhang |Done
Create Video table, having 6 columns, VIDEO_ID, PRODUCT_ID, VIDEO_NAME, Video_URL, VIDEO_DESCRIPTION and VIDEO_LENGTH| Jaturaporn Phromsa­nga |Done 
Create Url table, having 4 columns, URL_ID,PRODUCT_ID, URL and DISPLAY_TEXT|Jixuan Chen | Done
Create Url.java corresponding to Url table|Jixuan Chen | Done
Create Video.java corresponding to Video table| Jaturaporn Phromsa­nga |Done 
Modify EditProductBean.java to provide support for add and remove of pdf files|JiaweiZhang |Done
Modify RecommendedProduct.xhtml to put register button to go to collect customer detail page at both top and bottom of the page and having different text whether trial is available for the product| Jaturaporn Phromsa­nga |Done 
Create CollectCustomerDetailBean.java and move fuction for collecting customer detail from AnswerQuestionBean.java to CollectCustomerDetailBean.java, then Modify CollectCustomerDetail.xhtml regarding the above change. This bean should contain one Customer object, which is similar to how the answer questions bean is done currently | Jaturaporn Phromsa­nga |Done 
Modify CollectCustomerDetail.xhtml head text to show different text whether trial is available for the product and if the trial is available, add check box to lets prospects choose whether they want to try a trial | Jaturaporn Phromsa­nga |Done 
Modify AnswerQuestionBean.java to link to recommendation product page instead of collect customer detail after recommended product have been chosen| Jaturaporn Phromsa­nga |Done 
Modify EditProductBean.java to provide support for add and remove of url|Jixuan Chen | Done
Modify RecommendedProductBean.java to initiate and set the different text depending on availability of trial, go to collect customer detail page after the register buttons are clicked| Jaturaporn Phromsa­nga |Done 
Modify CollectCustomerDetailBean.java to have a method which returns a different string depending on availability of trial, after the submit buttons are clicked and store prosect detail to DB, go to thank you page| Jaturaporn Phromsa­nga |Done 
Modify CreateProductBean.java to provide support for add and remove of pdf files|JiaweiZhang |Done
Modify CreateProductBean.java to provide support for add and remove of video links|YuWenYuan |Done
Modify EditProduct.xhtml to display configuration tools for pdf, video link and url |JiaweiZhang & Jixuan Chen |Done
Modify CreateProductBean.java to provide support for add and remove of url |YuWenYuan |Done
Modify RecommendedProduct.xhtml and RecomendedProductBean.java to display full content of product recommendation page| Jixuan Chen & Mingjun Wu|Done
Confiure relationship OneToMany for url, pdf and videoLink in Product.java |JiaweiZhang & Jixuan Chen |Done