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


## Search Skill Keywords ##

`
HTTP GET /SearchKeywords/{keyword}
`

Example :
`http://www.mexuz.com:8080/Tradiz/api/SearchKeywords/paint`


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



## Get Tradees ##
 get top {limit} tradees within {radius} KM of user location, {default} sort is used if no sort column is provided 

`HTTP GET <server>/GetTradees/{userLat}/{userLong}/{radius}/{searchPhrase}/{columns}/{sort}/{limit}/{offset}?{filter}`

Example:
to get top 10 tradees within 10.0 KM of the location below who they have roof in their profile keywords you can call : 

`http://www.mexuz.com:8080/Tradiz/api/GetTradees/-33.7327400/151.1470990/10.0/roof/*/default/10/0?1=1`
***

filter could be like 'availability<10 and availability>5' 

***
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


## Get Favorite Tradees for user ## 

`HTTP GET <application path>/GetFavorites/{userId}`

Example : 
`http://www.mexuz.com:8080/Tradiz/api/GetFavorites/1`

***
## Save Favorite  ##
`HTTP GET <application path>/SaveFavorite/{userId}/{tradeeId}`

Example : 

`http://www.mexuz.com:8080/Tradiz/api/SaveFavorite/1/1`

***
##    Get Current User Id ##

This method retrieves current user's ID by passing UUID to it 

HTTP GET to <app server>/GetCurrentUserId/{UUID}

Example

`http://www.mexuz.com:8080/Tradiz/api/GetCurrentUserId/AC7FE0B7-4E03-4C8A-A117-6180971E9C57`


***

## Get Work History ##
`HTTP GET /GetWorkHistory/{tradeeId}`
This call will return all jobs who are awarded to the TradeeId ordered by started date, this will be used to render work history page. 

Example:

`http://www.mexuz.com:8080/Tradiz/api/GetWorkHistory/1`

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
## Request a Callback ##

HTTP POST /RequestACallBack/{tradeeId}/{userId}/{contactNumber}/{callBackTime}

Example 
`http://www.mexuz.com:8080/Tradiz/api/RequestACallBack/1/2/0416587458/today-any-time`




## Get My Quote Requests ##

HTTP GET <app server>/GetMyQuoteRequests/{tradeeId}

Example 
`http://www.mexuz.com:8080/Tradiz/api/GetMyQuoteRequests/1`



## Introduce ##

HTTP POST <app server>/Introduce/{who}/{toWhom}/{introducer}/{subject}

Example 
`http://www.mexuz.com:8080/Tradiz/api/Introduce/1/5/3/Talk about job id 5`

## Get Booked Time ##
This shows all booked times for tradee number = 1 

`HTTP GET /GetBookedTimes/{tradeeId}/{date}`


Example : 

`http://mexuz.com:8080/Tradiz/api/GetBookedTimes/1/*`


***
## Register Application for Notification ##
This method is to be called first time when app runs on the device and it needs to pass application token key & UUID to the server so that we can send notifications to the app.

POST to <application path > /RegisterDeviceToken/{token}/{uuid}

example : 

`http://www.mexuz.com:8080/Tradiz/api/RegisterDeviceToken/4334c3w43cesserwsdfdsradsgdsdgdg/d4353532535`


To test see if notification is working , please call this GET api through the browser, ActionKey is a key to link user back to the record in app . 

HTTP POST <app server>/SendPushNotification/{userId}/{actionKey}/{badge}/{message}

example is:

`http://www.mexuz.com:8080/Tradiz/api/SendPushNotification/1/JobId_1/1/You got new quote request`


***
## Share Job Details With ##

`HTTP POST /ShareJobWith/{jobId}/{tradeeId}"

 Example : 
`http://www.mexuz.com:8080/Tradiz/api/ShareJobWith/1/1`




***

## Get Booked Dates : ##

This shows all booked dates for user 

`HTTP GET <server>/GetBookedDates/{tradeeId}/`

Example:
`http://mexuz.com:8080/Tradiz/api/GetBookedDates/1`


***
## Book Tradees time ##
` HTTP POST <server>/BookeTradeesTime/{TradeeId}/{date}/{fromTime}/{toTime}`

Example 
POST to HTTP://www.mexuz.com:8080/Tradiz/api/BookeTradeesTime/1/2017-03-03/8:30/12:30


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

## Upsert a Tradee ##

HTTP POST to <application URL > /UpsertTradee/{TradeeId}|new

this method will update or insert a tradee , if TradeId=new it will create new record , if TradeeId is existing integer number , it will update that record,  if TradeId is invalid tradeeId , it won't do anything . 

You need to post message payload in json form of key values from below elements : 


    {
     "FullName": " Enter full name for tradee in string ",
     "ABN":" enter ABN number for tradee in string" ,
     "Email":"Email address for tradee in string ",
     "ImageURL":" a valid URL to an existing image , you need to use upload method to upload image and get the URL first",
     "ImageURL2":" second image url for tradee ",
     "ImageURL3":" third image url for tradee ",
     "ImageURL4":" Forth Image url for tradee " ,
     "BusinessName":"Business name for tradee",
     "Phone":"a valid phone number for tradee as string ",
     "Mobile":"a valid mobile number as string",
     "Keywords":"keywords of what tradee is working on separated by comma as string " ,
     "Address":" address for tradee as string ",
     "Postcode":" Postcode for tradee as string ",
     "Suburb":" A valid suburb name for tradee's address as string ",
     "State":"Valid state name for address as string ",
     "Country":" valid country 2 characters , if you don't provide it will be 'AU' for Australia as default value ",
     "CurrentLat":"Current Latitude of the trader in Double , this value needs to be update every time trader logs in or    
       every 20 minute on the background",
     "CurrentLong":"Current Longitude of the trader in Double , this value needs to be updated every time trader logs in or 
       ever 20 minute when app is running on the background",
     "LastLoginDate":" Last time tradee runs the app, this value has to be updated every time tradee is using app, value is 
        in DateTime format like 2005-12-05 10:00:00",
     "MembershipStatus":"this is an integer showing status of the membership for active tradees its 1, for inactive 
         tradees -1 ,  if tradee just been created but not active its 0 ",
     "Rank":" Rank of a tradee a integer number between 0 -5 " ,
     "Rate":" Hourly rate of a tradee is an integer number ",
     "Availability":" is a integer number showing first day when tradee is free, 0 is now , 1 is tomorrow , etc",
     "NumberOfJobs":" Number of jobs which tradee has completed ",
     "PositiveFeedbacks":" number of positive feed-backs tradee is received" ,
     "NegativeFeedbacks":" number of negative feed-backs tradee is received",
     "NeutralFeedbacks":" number of negative feed-backs tradee is received",
     "CurrentSuburb":" Current suburb where tradee is working mapped from his current lat,long through /GetSuburbName 
       Service",
     "DeviceType" :" Device type of user as string " ,
     "UUID" :" Device Unique Identifier"
     }



Example below shows how to update tradee ID =123 


http://www.mexuz.com:8080/Tradiz/api/UpsertTradee/123
   {
     "FullName": " Yousef Hosseini",
     "ABN":"1234" ,
     "Email":"uozef1@me.com",
     "ImageURL":"https://addons.cdn.mozilla.net/user-media/userpics/1/1858/1858053.png?modified=1480043415",
     "ImageURL2":"https://addons.cdn.mozilla.net/user-media/userpics/1/1858/1858053.png?modified=1480043415",
     "ImageURL3":"https://addons.cdn.mozilla.net/user-media/userpics/1/1858/1858053.png?modified=1480043415",
     "ImageURL4":"https://addons.cdn.mozilla.net/user-media/userpics/1/1858/1858053.png?modified=1480043415" ,
     "BusinessName":"Caspian Painting",
     "Phone":"80203033",
     "Mobile":"0416587458",
     "Keywords":"Painting, Painter, Paint , Decoration , Internal design" ,
     "Address":"B206/6-14 Dumaresq St",
     "Postcode":"2073",
     "Suburb":"Gordon",
     "State":"NSW",
     "Country":"AU",
     "CurrentLat":132.1123,
     "CurrentLong":151.2223,
     "LastLoginDate":"2017-12-05 10:00:00",
     "MembershipStatus":0,
     "Rank":4 ,
     "Rate":700,
     "Availability":0,
     "NumberOfJobs":0,
     "PositiveFeedbacks":20 ,
     "NegativeFeedbacks":20,
     "NeutralFeedbacks":10,
     "CurrentSuburb":"Pymble",
     "DeviceType" :" Android 10",
     "UUID" :"AC7FE0B7-4E03-4C8A-A117-6180971E9C57" 
   }


for updating tradee id=4 lat and long you can go 

http://www.mexuz.com:8080/Tradiz/api/UpsertTradee/4

   {
     "CurrentLat":123,
     "CurrentLong":151.1
   }





***

Upload Image Multipart to server : 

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





***

## Get Work History  ##

http://www.mexuz.com:8080/Tradiz/api/GetWorkHistory/{tadeeId}

`Example `
`http://www.mexuz.com:8080/Tradiz/api/GetWorkHistory/1`


This will return all awarded jobs to the specified tradee sorted by project start date .



