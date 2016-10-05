##Conclusion
**User stories and Acceptance test**
Sprint | Number of all user stories | Number of pass user stories | Number of fail user stories
|---|---|---|---|  

##Sprint1
**As an administrator I need a web page that lets me create as many as questions I want with a yes / no answer**

1.[passed]A web page with a NEW QUESTION button

2.[passed]NEW question action requires following inputs:

     ­ Question number (auto ­populated & read­only)

     ­ Question Text

     ­ Answer Type (Yes / No)

3.[passed]Save and display question

##Sprint2
**As a prospect I presented the question and answer format so I can provide my response**

1.[passed]Prospect viewing the web page sees the question in format: ID. Question

2.[passed]Answer format is presented under the question as per wire frame

3.[passed]Prospect can enter the answer and click SAVE 

4.[passed]Prospect is given a message "Thanks!" 

**As an administrator I need to delete a question when it is no longer required.**

1.[passed]DELETE action next to each created question.

2.[passed]User confirmation: "Are you sure you want to
delete this question?" with Cancel / Delete actions. ­
Focus on CANCEL action.

3.[passed]Delete: Deletes question and refreshes page.

4.[passed]Cancel: Cancels action. passed

**As an administrator I need to see a list of all prospects and the answers of their questions so I can provide these information to the sales team**

1.[passed]An action from the admin page that returns a list of respondents to the screens

2.[passed]Format of response: #, Date, Prospect Details (multiple columns), Question ID, Question,
Response, Recommended Product, Trial

3.[passed]EXPORT action that exports the response in CSV format.

**As an administrator I can create a multiple choice question.**

1.[passed]When creating the question I can list the possible answers to that question.

2.[passed]If the administrator choose not to enter any possible answer then it should be treated as a yes / no question.

##Sprint3
**As an administrator I need to add new or edit products to the product list. [6]**

1.[passed]Add button that opens form for detail input:
     Product Name: 
     Active: Yes / No
     Trial: Yes / No
     If Trial = Yes then:
        Provisioning URL
        Provisioning Username
        Provisioning Password

**As an administrator I need to view the product list. [5]**

1. [passed]Product Maintenance button that opens product management page.

2. [passed]List of products displayed with appropriate actions.

##Sprint4
**As a prospect, I need to be shown the product overview, the product brochures, product videos and other related links to the product so that I can know more about the product [13]**

1. [passed]Display the product recommendation page according to the mock up page provided by Matt.

2. [passed]All four sections - html overview, pdf document links, embedded videos and  urls must be displayed

**As an administrator, I need to see the range of the possible values for each product.**

1.[passed] Have a range table with 4 columns: Showing the detail for all products which is product name, min value, max value, active/non-active
 
2.[passed] The range table should be above the question table

3.[passed]Refresh values every time the page is accessed

**As an administrator, I need to be able to add the product weightage to each of the question option so that this data can be used in product recommendation [3]**

1.[passed] In the maintain question page has a table with product as a column and option as a row
2.[passed] In the table, each cell will contain a input field for the weightage to be entered
3.[passed] Validate input to be only integer
4.[passed] For the new option default weight to be 0
5.[passed] Store data after click SAVE button

**As an administrator, I need to be able to view the product weightage on the maintain question page so that I can have an overview of all the weightage configuration[3]**

1.[passed]Have a table to display weight in the maintain question page with product as a column and option as a row
2.[passed]Display product weightage for each question options.

**As an administrator, I need to be able to write product overview in HTML format for each of our the products so that I can customize the product recommendation page for the product [5]**

1. [passed]Retrieve the string saved in the database and display to administrator
2. [passed]This text is editable
3. [passed]Indicate clearly that HTML should be entered for this field
4. [passed]SAVE button to save the text entered

##Sprint5
**As a prospect , first get the recommended page before answer the personal details.**

**As a prospect , I need to be able to start a free trial of the recommended product by receiving an email.**

1.[passed]Create manually demo company.
2.[passed]On the contact page , if the free trail is available  for the product , there should be a check box for the prospect to indicate whether they want to start a free trial or not. 
3.[passed]If the prospect chose to start a free trial , they will receive an email with logging information (URL , the trial ) 
4.[passed]User can login the trail system with username and password

**As an administrator, I need to be able to save and edit URLs so that they can be shown as additional links to the prospects [5]**

1.[passed]display existing links to the administrator
2.[passed]ADD button will open a pop up so the URL, text to be displayed as the link can be captured
3.[passed]EDIT and DELETE button to change the saved URLs

**As an administrator, I need to be able to save and edit links to pdf documents so that they can be shown as product brochures to the prospects [8]**

1.[passed]display existing pdf links to the administrator
2.[passed]ADD button will open a pop up so document name, document url can be captured, also provide upload of document thumbnail
3.[passed]Indicate maximum thumbnail size to administrator
4.[passed]EDIT and DELETE button to change the saved documents

**As an administrator, I need to be able to save and edit links to videos so that they can be shown as product videos to the prospects [8]**

1.[passed]display existing video links to the administrator
2.[passed]ADD button will open a pop up so video name, video url, video description and video length can be captured
3.[passed]Allow upload of thumpnail with the size 200 * 60
4.[passed]EDIT and DELETE button to change the saved video links

**As an administrator, I need to be able to preview the product recommendation page so that I can see the effect of my editions [13]**

1.[passed]The displayed data must be from memory, so that any recently made changes that are not yet persisted in the database will be reflected on the preview