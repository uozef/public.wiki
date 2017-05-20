Welcome to the Tradiz wiki!
# APIs #



## GET My Submitted Quotes ## 
`HTTP GET <App Server>/GetMySubmittedQuotes/{tradeeId}`

Example 
`http://mexuz.com:8080/Tradiz/api/GetMySubmittedQuotes/1`

## 
***


## Get Submitted Quotes For Client ## 
`HTTP GET <App Server>/GetMySubmittedQuotesForClient/{tradeeId}/{clientId}`

Example 
`http://mexuz.com:8080/Tradiz/api/GetMySubmittedQuotesForClient/2/1`

## 
***

## Get Quotes By JobId ##

`HTTP GET <App Server>/GetQuotesByJob/{jobId}`

Example: 
`http://mexuz.com:8080/Tradiz/api/GetQuotesByJob/1`


***
## Get Qoutes By Tradee ##
HTTP GET <App Server>/GetQuotesByTradee/{tradeeId}

Example:
 `http://mexuz.com:8080/Tradiz/api/GetQuotesByTradee/1`


##

## SignIn ##
HTTP GET <App Server>/SignIn/{emailId}/{password}

Example:
 `http://mexuz.com:8080/Tradiz/api//SignIn/emailId@tet.com/fdfd`


##


## Send SMS auth-code to validate a mobile number ##
To validate a mobile number,  first you need to call this API and this will SMS a 4 digit code to mobile number 
`HTTP POST <APP server >/SendAuthSMS/{mobileNumber}`
Example : 
`http://www.mexuz.com:8080/Tradiz/api/SendAuthSMS/0416587458`

***
To verify mobile number, user should enter the SMS code into your app and you need to pass it to the following API .
 
## Verify a  mobile number through auth-code ##
`HTTP POST <App Server>/VerifyMobilePhone/{mobileNumber}/{code}
Example 
`http://www.mexuz.com:8080/Tradiz/api/VerifyMobilePhone/0416587458/8851`
##



***

## Create New Invoice and submit items ## 

To create new invoice , you need to call two API's , first one will return and InvoiceID which you will use in the second calls , Second calls will add item to invoice and one invoice can have multiple invoice items. 

To get new Invoice Number  you should first call : 
API Syntax 
`
HTTP GET <App Server>/GetNewInvoiceId/{tradeeId}/{clientId}/{JobId}
`
Example : 

`http://www.mexuz.com:8080/Tradiz/api/GetNewInvoiceId/1/1/1`
return value is an integer number .




then you should call second API which registers Invoice Items : 



Syntax:
`
HTTP POST <App Server> /RegisterInvoiceItem/{invoiceId}/{materialCost}/{laborCost}
{Item Description} 
`

Please note Item Description will be a message payload 
Example 

`https://mexuz.com:8443/Tradiz/api/RegisterInvoiceItem/17/400/200
This is Item Description for item 2 
`


***

## Submit a Quote ##

HTTP POST TO `<App Server>/SubmitAQuote/{jobId}/{tradeeId}/{validity}/{laborCost}/{materialCost}/{durtion}`
`{Work Description}`

You need to post work description as free text in message payload .

###
Example : 


`HTTP POST to : https://mexuz.com:8443/Tradiz/api/SubmitAQuote/1/1/20/2200/540/40`

{Job Description should be posted as message payload}`



## Register a user or tradesman ##

HTTP POST 
`https://mexuz.com:8443/Tradiz/api/Register`

`{
"CCNumber":"4242424242424242",
  "ExpiryMonth":"01",
    "ExpiryYear":2018,
     "CVC":"200",
      "IsTradesman":"True",
	"FullName":"Test user 2",
	 "ABN":"132323232",
	  "Email":"test2@gmail.com",
	  "Address":"22 Reynolds St, Pymble",
	  "Postcode":"2073",
	  "Suburb":"Pymble",
	  "State":"NSW",
	  "Country":"AU",
	  "CurrentLat":131.11,
	  "CurrentLong":151.1,
          "Password":"@aynpass",
          "Keywords":"comma seperated keywords",
          "ImageURL":"This is user profile pic",
          "ImageURL2":"This is another image ",
          "LogoURL":"This is Logo URL for Trademan users "
          "CurrentLat":131.11,
          "CurrentLong":151.11,
          "UUID":"Device UUID" ,
          "DeviceType":"phone type and version of IOS or Android",
          "ProfileDescription":" Text Description for the user profile " ,
          "Mobile":" mobile number of the user" , 
          "Phone":" Phone number of the user or contact number of the business " ,
          "BusinessName"," Business Name for Tradesmen " 
}
`

Please note , if you set "isTradesman":false , this user won't be listed in the app , however if you set this to true , then user should provide a valid credit card and will commit to monthly plan . This method should be called in HTTPS mode .




## Get Feedback Summary ## 
HTTP GET <App server >/GetFeedbackSummary/{tradeeId}

Example 

`http://www.mexuz.com:8080/Tradiz/api/GetFeedbackSummary/1`

***

***
## Get Feedback Details ## 

HTTP GET <App server >/GetFeedbackDetails/{tradeeId}

Example 

`http://www.mexuz.com:8080/Tradiz/api/GetFeedbackDetails/1`

***




##    Get Current User Id ##

This method retrieves current user's ID by passing UUID to it 

HTTP GET to <app server>/GetCurrentUserId/{UUID}

Example

`http://www.mexuz.com:8080/Tradiz/api/GetCurrentUserId/AC7FE0B7-4E03-4C8A-A117-6180971E9C57`


***





## Get My Jobs by Status ## 
`HTTP GET /GetMyJobsByStatus/{userId}/{status}`
This API is to be used to list current user's submitted jobs by status , for example to get all Open Jobs for current user you can do 
'http://www.mexuz.com:8080/Tradiz/api/GetMyJobsByStatus/1/0'

This call can be used to render list of jobs in 'Request a Quote' popover page . 


****

## Request a Quote ##
HTTP POST /RequestAQuote/{jobId}/{tradeeId}
This will send a request a quote for specific job to the tradee 

 Example : 
`http://www.mexuz.com:8080/Tradiz/api/RequestAQuote/1/1`



***

## Request a Visit ##
HTTP POST /RequestAVisit/{tradeeId}/{When}/{Where}

 Example 

`http://www.mexuz.com:8080/Tradiz/api/RequestAVisit/3/Tomorrow/Sydney`


***



## Get My Quote Requests ##

HTTP GET <app server>/GetMyQuoteRequests/{tradeeId}

Example 
`http://www.mexuz.com:8080/Tradiz/api/GetMyQuoteRequests/1`









## Get Jobs ##
Similar to get Tradees , this will list all the jobs within radius of a  location : 

`HTTP GET <server>/GetJobs/{userLat}/{userLong}/{radius}/{searchPhrase}/{columns}/{sort}/{limit}/{offset}?{filter}`

Example:

`http://www.mexuz.com:8080/Tradiz/api/GetJobs/-33.7327400/151.1470990/10.0/*/*/default/10/0?1=1`


***

## Upsert a  Job ( Insert and Update )  ##
This method will insert or update job details into Jobs Table , if {JobId} is already exists , it will update the job , if jobId=new ,  it will create new job , and JobId will automatically assigned based on auto number .

HTTP POST <server>/UpsertJob/{JobId}|new

    {
      "Budget": "min value of the budget in int example is 200 " ,
      "BudgetMax" : "Max value of the budget in int ",
      "Short_Description": "short Desc value", 
      "Long_Description":" long desc value", 
      "Keywords":"keywords value ", 
      "Status": "Status is a integer , put 0 for new jobs " ,
      "AwardedTo": " this is the tradees id which gets the job , don't supply on post new job ",
      "ImageUrl1": "URL of the image 1 if any" ,
      "ImageUrl2" : "URL of the image 2 if any ",
      "ImageUrl3": " URL of the image 3 if any " ,
      "ImageUrl4": " URL of the image 4 if any " ,
      "VideoUrl": "URL of the video if any",
      "SubmittedBy": "Integer ID of the current mobile user who uploads images and submits the record",
      "SubmitionDate": " current date & time recorded as string " ,
      "StartDate": "start date of the job as string " ,
      "EndDate : "job end date as string " ,
      "FinalCost" :" final cost of the job , this will get updated in other pages , don't supply in the post new job page "
      "JobAddress":" Address of the job as string " ,
      "JobLat":" Job address Latitude, fill with users current Lat for the moment, later we need to pass address to Google API and get LAT / Long  " ,
      "JobLong":" Job Longitude"
 }







Example:
    Create new job:
    http://www.mexuz.com:8080/Tradiz/api/UpsertJob/new
    {
      "Budget":"100",
      "Long_Description":"I have a mobile app development job",
      "Short_Description":"Mobile app dev job"
      ...
    }



    update JobId=23
    http://www.mexuz.com:8080/Tradiz/api/UpsertJob/23
     
        {
           "Budget": 200 ,
           "Short_Description": "short Desc value", 
           "Long_Description":" long desc value", 
           "Keywords":"keywords value ", 
           "Status": 0 ,
           "AwardedTo": 1,
           "ImageUrl1": "http://www.mexuz.com/tradiz_uploads/p1.jpg" ,
           "ImageUrl2" : "http://www.mexuz.com/tradiz_uploads/p1.jpg",
           "ImageUrl3": "http://www.mexuz.com/tradiz_uploads/p1.jpg" ,
           "ImageUrl4": "http://www.mexuz.com/tradiz_uploads/p1.jpg" ,
           "VideoUrl": "http://www.mexuz.com/tradiz_uploads/p1.jpg",
           "SubmittedBy": "1",
           "SubmitionDate": "01-02-2017" ,
           "StartDate": "01-02-2017" ,
           "EndDate" : "01-04-2017" ,
           "FinalCost" :200,
           "JobAddress" : "81 Merrivale Rd ,Pymble",
           "JobLat" : 31.2323232,
           "JobLong": 151.3323242
 
     }



***


HTTP POST to /upload"
Please note that you need to encrypt your stream into "multipart/form-data" for server to accept the file . 

HTML example:

    <html>
    <body>
	<h1>File Upload </h1>

	<form action="www.mexuz.com:8080/Tradiz/api/upload" method="post" enctype="multipart/form-data">

	   <p>
		Select a file : <input type="file" name="file" size="45" />
	   </p>

	   <input type="submit" value="Upload It" />
	</form>

</body>
</html>


Return is the URL to the uploaded resource ( image ) 






