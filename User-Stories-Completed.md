##Conclusion
**The software increment being delivered (User stories)**

Sprint | Number of all user stories | Number of completed user stories | Number of incomplete user stories
---|---|---|---
1|3|1|2
2|5|5|0
3|6|6|0
4|6|5|1
5|7|7|0 

**The software increment being delivered (Acceptance tests)**

Sprint | Number of all acceptance tests | Number of passed acceptance tests | Number of failed acceptance tests
---|---|---|---
1|10|3|7
2|16|16|0
3|16|16|0
4|19|18|1
5|20|20|20 

**Actual velocity vs Estimated velocities** 

![](http://i533.photobucket.com/albums/ee336/Kaidou_kaoru/velo_zpsrn4nlcny.jpg)

##Sprint1
**1. [Completed] As an administrator, I need a web page that lets me create as many as questions I want with a yes / no answer.**

*::Acceptance tests::*

1. [passed]A web page with a NEW QUESTION button

2. [passed]NEW question action requires following inputs:

     * Question number (auto ­populated & read­only)

     * Question Text

     * Answer Type (Yes / No)

3. [passed]Save and display question

**2. [Incompleted] As an administrator, I need to delete a question when it is no longer required.**

*::Acceptance tests::*

1. [failed]DELETE action next to each created question

2. [failed]User confirmation: "Are you sure you want to
delete this question?" with Cancel / Delete actions and ­
focus on CANCEL action

3. [failed]Delete: Deletes question and refreshes page

4. [failed]Cancel: Cancels action

**3. [Incompleted] As an administrator, I need to edit a question so I can correct errors.**

*::Acceptance tests::*

1. [failed]EDIT button for created questions that opens question setup page 

2. [failed]User can edit all elements of a question in the same manner as NEW question action

3. [failed]SAVE action that saves and returns to display view

##Sprint2
**1. [Completed] As a prospect, I need to be presented with the question and answer format so I can provide my response.**

*::Acceptance tests::*

1. [passed]Prospect viewing the web page sees the question in the format: ID. Question

2. [passed]Answer format is presented under the question as per wire frame

3. [passed]Prospect can enter the answer and click SAVE 

4. [passed]Prospect is given a message "Thanks!" 

**2. [Completed] As an administrator, I need to delete a question when it is no longer required.**

*::Acceptance tests::*

1. [passed]DELETE action next to each created question

2. [passed]User confirmation: "Are you sure you want to
delete this question?" with Cancel / Delete actions and ­
focus on CANCEL action

3. [passed]Delete: Deletes question and refreshes page

4. [passed]Cancel: Cancels action

**3. [Completed] As an administrator, I need to edit a question so I can correct errors.**

*::Acceptance tests::*

1. [passed]EDIT button for created questions that opens question setup page 

2. [passed]User can edit all elements of a question in the same manner as NEW question action

3. [passed]SAVE action that saves and returns to display view

**4. [Completed] As an administrator, I can create a multiple choice question.**

*::Acceptance tests::*

1. [passed]When creating the question I can list the possible answers to that question

2. [passed]If the administrator chooses not to enter any possible answer then it should be treated as a yes / no question

**5. [Completed] As an administrator, I need to see a list of all prospects and the answers to all questions so I can provide this information to the sales team.**

*::Acceptance tests::*

1. [passed]An action from the admin page that returns a list of respondents to the screens

2. [passed]Format of response: #, Date, Prospect Details (multiple columns), Question ID, Question,
Response, Recommended Product, Trial

3. [passed]EXPORT action that exports the response in CSV format

##Sprint3 
**1. [Completed] As an administrator, I need to add email address configuration to administrator control panel. [2]**

*::Acceptance tests::*

1. [passed]An administrator can edit the email address that notifications are sent to

2. [passed]Cannot be blank

**2. [Completed] As an administrator, I need to notification to demand generation team. [8]**

*::Acceptance tests::*

1. [passed]When a prospect has entered personal information and pushed SUBMIT an email should be sent to the demand generation team with the appropriate data for follow-up

     ::Format of an email::
          
          To: <address as configured by admin>
          Subject: New prospect registration
          Body: 
               A prospect has completed the online product recommendation survey.
               Name:  (First + Last)
               Company:
               Email:
               Phone:
               Country:
               Business Type:

               Add to MYOB newsletter list: Yes/No

               Recommended Product:
               Trial Site Provisioned: 

               Responses to questions:
               Question x: .....
               Answer: ...

**3. [Completed] As an administrator, I need to add a details capture section to the recommendation form. [4]**

*::Acceptance tests::*

1. [passed]Positioned below the recommendation

2. [passed]Contains fields: First Name (mandatory), Last Name (Mandatory), Email Address (Mandatory), Phone, Company Name, Country, Business Type, Personal Message

3. [passed]Opt-in to mailing list check box: "I'd like to subscribe to the latest newsletter from MYOB"

4. [passed]Validate email address is appropriate format

5. [passed]Paragraph of the section: 
     If recommendation does not allow a trial then
     "Please complete the below details to have someone from MYOB contact you with more details for the recommended product."
     If recommendation allows a trial then
     "Please complete the below details to have someone from MYOB contact you with more details, or to proceed with a free trial of the recommended product." 

6. [passed]Submit button which records the data in the database

7. [passed]After submitting move to the new screen with the message: "Thanks."

8. [passed]After "Submit" is pushed then write responses + prospect info to the database

**4. [Completed] As an administrator, I need to apply MYOB branding to prospect Q&A pages. [13]**

*::Acceptance tests::*

1. [passed]Apply this look and feel similar to MYOB website:

     * https://www.myob.com/au/enterprise/software-systems/exo-erp
     * https://www.myob.com/au/enterprise/contact-us

2. [passed]Font = Ubuntu for titles, Arial for text,
Primary colour = #5C247B,
Secondary colour = #00959A

**5. [Completed] As an administrator, I need to add new or edit products to the product list. [6]**

*::Acceptance tests::*

1. [passed]Add button that opens form for detail input:
     Product Name: 
     Active: Yes / No
     Trial: Yes / No
     If Trial = Yes then:
        Provisioning URL
        Provisioning Username
        Provisioning Password

**6. [Completed] As an administrator, I need to view the product list. [5]**

1. [passed]Product Maintenance button that opens product management page

2. [passed]List of products displayed with appropriate actions

##Sprint4
**1. [Completed] As a prospect, I need to be shown the product overview, the product brochures, product videos and other related links to the product so that I can know more about the product. [13]**

*::Acceptance tests::*

1. [passed]Display the product recommendation page according to the mock-up page provided by Matt

2. [passed]All four sections - HTML overview, pdf document links, embedded videos, and URLs must be displayed

**2. [Incompleted] As a prospect, I need to be recommended a product according to the answers I provided so that I can know which product is the most suitable for me. [8]**

*::Acceptance tests::*

1. [failed]Recommended product is chosen according to the accumulated weighting of the products from all the answered questions and the product with the most weight will be recommended

2. [passed]Capture the product recommendation in the database

3. [passed]display different text according to whether a trial is available for the product

**3. [Completed] As an administrator, I need to see the range of the possible values for each product.**

*::Acceptance tests::*

1. [passed]Have a range table with 4 columns: Showing the detail for all products which is product name, min value, max value, active/non-active
 
2. [passed]The range table should be above the question table

3. [passed]Refresh values every time the page is accessed

**4. [Completed] As an administrator, I need to be able to add the product weight to each of the question options so that this data can be used in product recommendation. [3]**

*::Acceptance tests::*

1. [passed]In the maintain question page has a table with product as a column and option as a row

2. [passed]In the table, each cell will contain an input field for the weight to be entered

3. [passed]Validate input to be integer only

4. [passed]For the new option default weight to be 0

5. [passed]Store data after click SAVE button

**5. [Completed] As an administrator, I need to be able to view the product weight on the maintain question page so that I can have an overview of all the weight configuration. [3]**

*::Acceptance tests::*

1. [passed]Have a table to display weight in the maintain question page with product as a column and option as a row

2. [passed]Display product weight for each question options.

**6. [Completed] As an administrator, I need to be able to write product overview in HTML format for each of our the products so that I can customize the product recommendation page for the product. [5]**

*::Acceptance tests::*

1. [passed]Retrieve the string saved in the database and display to administrator

2. [passed]This text is editable

3. [passed]Indicate clearly that HTML should be entered for this field

4. [passed]SAVE button to save the text entered

##Sprint5 (Have not been demo to customer to indicate if they pass acceptance tests yet)
**1. [Completed] As a prospect, first get the recommended page before answer the personal details. [3]**

*::Acceptance tests::*

1. [passed]Go to the recommended page before answer the personal details page 

**2. [Completed] As a prospect, I need to be able to start a free trial of the recommended product by receiving an email. [28]**

*::Acceptance tests::*

1. [passed]Create manually demo company.

2. [passed]On the contact page , if the free trail is available  for the product , there should be a checkbox for the prospect to indicate whether they want to start a free trial or not. 

3. [passed]If the prospect chose to start a free trial , they will receive an email with logging information (URL , the trial ) 

4. [passed]User can log in the trail system with username and password

**3. [Completed] As an administrator, I need to be able to save and edit URLs so that they can be shown as additional links to the prospects. [5]**

*::Acceptance tests::*

1. [passed]Display existing links to the administrator

2. [passed]ADD button will open a pop-up so the URL, text to be displayed as the link can be captured

3. [passed]EDIT and DELETE button to change the saved URLs

**4. [Completed] As an administrator, I need to be able to save and edit links to pdf documents so that they can be shown as product brochures to the prospects. [8]**

*::Acceptance tests::*

1. [passed]Display existing pdf links to the administrator

2. [passed]ADD button will open a pop-up so document name, document URL can be captured, also provide upload of document thumbnail

3. [passed]Indicate maximum thumbnail size to administrator

4. [passed]EDIT and DELETE button to change the saved documents

**5. [Completed] As an administrator, I need to be able to save and edit links to videos so that they can be shown as product videos to the prospects. [8]**

*::Acceptance tests::*

1. [passed]Display existing video links to the administrator
2. [passed]ADD button will open a pop-up so video name, video URL, video description and video length can be captured
3. [passed]Allow upload of thumbnail with the size 200 * 60
4. [passed]EDIT and DELETE button to change the saved video links

**6. [Completed] As an administrator, I need to be able to preview the product recommendation page so that I can see the effect of my editions. [13]**

*::Acceptance tests::*

1. [passed]The displayed data must be from memory so that any recently made changes that are not yet persisted in the database will be reflected in the preview

**7. [Completed] As a prospect, I need to be recommended a product according to the answers I provided so that I can know which product is the most suitable for me. [8]**

*::Acceptance tests::*

1. [passed]Recommended product is chosen according to the accumulated weighting of the products from all the answered questions and the product with the most weight will be recommended

2. [passed]Capture the product recommendation in the database

3. [passed]display different text according to whether a trial is available for the product


