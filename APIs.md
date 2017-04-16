Hotspice APIs

This module provides Authentication/Authorization feature for users.

| Version        | Modifications           | Modification By  | Updated At  |
| ------------------- |:------------------------|:--------------------|:--------------------|
| V 1.0      | Initial Draft | Arpit| - |


Below are the APIs:

  1.) /categories
        Description: This API is used for listing all the Categories.
        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML
        
        Sample Response:
        [
         {
           "categoryId": "58f31f25c039b962b5057b41",
           "categoryName": "Chef's Special",
           "dishes": null
         }
        ]
        

  2.) /categories
        Description: This API is used for adding a new Category.
        Method: POST
        Request Type: JSON/XML
        Response Type: JSON/XML
        
        Sample Request:
        {
	    "categoryName":"Chef's Special"
        }

        Sample Response:
        [
         {
            "categoryId": "58f31f25c039b962b5057b41",
            "categoryName": "Chef's Special",
            "dishes": null
         }
        ]
         
  3.) /dishes
        Description: This API is used for listing all the Dishes.
        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML

        
        Sample Response:
        [
         {
           "dishId": "58f348f2c039b962b5057b42",
           "dishName": "Punjabi Thali",
           "price": 90,
           "type": "veg"
         },
         {
           "dishId": "58f348fcc039b962b5057b43",
           "dishName": "Veg Thali",
           "price": 80,
           "type": "veg"
         }
       ]

  4.) /dishes
        Description: This API is used for adding a new Dish.
        Method: POST
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Request:
        {
	   "dishName":"Veg Thali",
     	   "price":80.0,
 	   "type":"veg"
        }

        Sample Response(Body):
        {
          "dishId": "58f34a89c039b962b5057b44",
          "dishName": "Veg Thali",
          "price": 80,
          "type": "veg"
        }

  5.) /categories/dishes/{categoryId}

        Method: PUT
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample URL: /categories/dishes/58f31f25c039b962b5057b41

        Sample Request:(List of dish ids)
        [
	    "58f348f2c039b962b5057b42",
	    "58f348fcc039b962b5057b43",
	    "58f34a89c039b962b5057b44"
        ]
        
        Sample Response:
        {
         "categoryId": "58f31f25c039b962b5057b41",
         "categoryName": "Chef's Special",
         "dishes": [
         {
           "dishId": "58f348f2c039b962b5057b42",
           "dishName": "Punjabi Thali",
           "price": 90,
           "type": "veg"
         },
         {
           "dishId": "58f348fcc039b962b5057b43",
           "dishName": "Veg Thali",
           "price": 80,
           "type": "veg"
          },
          {
            "dishId": "58f34a89c039b962b5057b44",
            "dishName": "Biryani",
            "price": 80,
            "type": "veg"
          }
        ]
      }

  6.) /orders

        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Request:
        {
             "id": "CQZDXL",
	     "name": "arpit",
  	     "email": "arpit@catchthatbus.com",
  	     "gender": "M",
  	     "dob": "2016-10-10",
  	     "phoneNumberCountryCode": "60",
  	     "phoneNumber": "107187566",
             "mobileVerified":"true"
        }

        Sample Response:
        {
         "message": "Success",
         "status": "0",
         "userDetails": {
             "id": "9ZYD5K",
             "name": "John Walsh",
             "email": "john.walsh@xyz.com",
             "gender": null,
             "dob": null,
             "password": null,
             "phoneNumberCountryCode": "60",
             "phoneNumber": "60107187566",
             "enabled": true,
             "secret": "75UHU5SVNX5JFBIR",
             "authenticationProvider": null,
             "mobileVerified": true
            }
       }

  7.) /orders

        Method: POST
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Request:
       {
	"orderedDishes":[
	{
	  "selectedDishId": "58f34a89c039b962b5057b44",
    	  "quantity":5,
	  "comments":"Extra spicy"
        }
	]
       }

        Sample Response:
        {
         "customerOrderId": "58f34e41c039b962b5057b46",
         "orderedDishes": [
         {
            "orderedDishId": "58f34e41c039b962b5057b45",
            "selectedDishId": null,
            "dish": {
              "dishId": "58f348f2c039b962b5057b42",
              "dishName": "Punjabi Thali",
              "price": 90,
              "type": "veg"
         },
         "quantity": 5,
         "comments": "Extra spicy"
         }
        ],
        "status": "PLACED",
        "statusCode": "0",
        "placedAt": 1492340289289
       }
   8.) /user/changePassword  (User side API. No need for integration.)
        
        Method: GET
        Request Type: JSON
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Request:
        /user/changePassword?id=2&token=e443cd6b-a29d-421-aaa8-3f8a4ba837f8

        Sample Response:
        {
         "message": "Success",
         "status": "0",
         "id": 2,
         "token": "ba8e64c7-34af-46a0-887e-e51ccfdf3ddd"
        }

   9.) /user/savePassword
        
        Method: POST
        Request Type: JSON
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Request:
        {
         "id":"2",
         "token":"ba8e64c7-34af-46a0-887e-e51ccfdf3ddd",
         "newPassword":"Welcome@156"
        }
	
        Sample Response:
        {
         "message": "Success",
         "status": "0",
        }

 10.) /user/updatePassword  (Change Password)
        
        Method: POST
        Request Type: JSON
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Response(Header):
        x-auth-token - 32bd3948-d1f2-4643-baaf-7f4f48b46352

        Sample Request:
        {
         "oldPassword":"Welcome@190",
         "newPassword":"Welcome@156"
        }
	
        Sample Response:
        {
         "message": "Success",
         "status": "0",
        }

   11.) /provide-session

        Method: POST
        Request Type: JSON
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Request:
        {
         "email":"john.walsh@xyz.com",
         "authenticationProvider": "Facebook"
        }
	
        Sample Response(Header):
        x-auth-token - 32bd3948-d1f2-4643-baaf-7f4f48b46352
        Sample Response(Body):
        {
         "message": "Success",
         "status": "0",
         "userDetails": {
            "id": "EHUOR2",
            "name": null,
            "email": null,
            "gender": null,
            "dob": null,
            "password": null,
            "phoneNumberCountryCode": "61",
            "phoneNumber": "419187566",
            "enabled": true,
            "secret": null,
            "authenticationProvider": null,
            "preferredCurrencyDetails": {
                "mainCountry": {
                "id": 1,
                "name": "Malaysia",
                "countryCode": "MY",
                "countryPhoneCode": 60,
                "availableCurrencies": [
                "MYR",
                "SGD"
            ],
            "mainCurrency": "MYR"
            },
            "countries": [
            {
               "id": 1,
               "name": "Malaysia",
               "countryCode": "MY",
               "countryPhoneCode": 60,
               "availableCurrencies": [
                  "MYR",
                  "SGD"
               ],
               "mainCurrency": "MYR"
            },
            { 
               "id": 2,
               "name": "Singapore",
               "countryCode": "SG",
               "countryPhoneCode": 65,
               "availableCurrencies": [
                 "MYR",
                 "SGD"
               ],
               "mainCurrency": "SGD"
            }
          ]
       },
       "preferences": null,
       "promotionalBalanceDetails": null,
       "mobileVerified": true
       }
     }

12.) /user-preference

        Method: POST
        Request Type: JSON
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Request:
        {
	 "userEmail":"arpit@catchthatbus.com",
	 "userPreferences" :{
		"Passenger_1": "Abhishek",
                "Passenger_2": "Arpit",
		"Preferred_Language":"ENG",
                "Preferred_Currency":"MYR"
	     }
        }

        Sample Response:
        {
         "message": "Success",
         "status": "0"
        }

13.) /logout

        Method: GET
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Request(Header):
        x-auth-token - 32bd3948-d1f2-4643-baaf-7f4f48b46352

        Sample Response:
        NO STATUS (Does not return anything)

14.) /user/resendRegistrationToken?userId=XYZ123

        Method: GET
        Header Param: X-CTB-KEY : awpdnk35mnsfo221knsds

        Sample Response(Body):
        {
         "message": "Success",
         "status": "0",
        }

       

| Status Codes        | Status Message           | What does it Mean ?  |
| ------------------- |:------------------------|:--------------------|
| 0      | Success | Operation succeeded.|
| 100      | Unknown Error Occurred | Operation failed with unknown reason.|
| 101    | Email address entered already exists.      | Operation failed. User need to register with different email. |
| 102    | User Not Found      | Operation failed. User details not found in System. |
| 103    | Invalid Old Password      | Operation failed. |
| 104    | Invalid parameters passed.      | Operation failed. |
| 105    | Incomplete parameters passed.      | Operation failed. |
| 106    | User details not found.      | Operation failed. User details not found in System. |
| 107    | User is not authorized to access the information for id:<user-id>      | Operation failed. |
| 108    | User changed the phone number. Verify phone number again.     | Client need to verify the phone number. Workflow of generateOTP and verifyWallet APIs.|
| 109    | New User Found. Need to verify wallet. | Client need to verify the phone number. Workflow of generateOTP and verifyWallet APIs.|
| 110    | Invalid token. | Operation failed. Invalid/Non existing token passed. |
| 111    | Your registration token has expired. Please register again. | Operation failed. |
| 113    | Phone Number/Phone Code not entered. | Operation failed. |
| 114    | Password must contain least 8 and maximum 30 characters. | Operation failed. |
| 115    | Password should have either one digit or one upper case or one special character. | Operation failed. |
| 116    | Password cannot contain whitespace characters. | Operation failed. |
| 117    | Phone number entered already exists. | Operation failed. |
| 118    | Existing user identified. User is logged in successfully. | Operation success. |
| 119    | Phone number entered already exists. Please try with another phone number. | Operation failed. |
| 120    | OTP entered is invalid. Please try again. | Operation failed. |
| 401    | Invalid username or password / Account not verified/ Bad Credentials     | Operation failed. Unauthorised Access. Or Account not verified. |
| 405    | Method Not Allowed      | Operation failed. Wrong method type used. |
| 500    | Required Api Key is missing. | Operation failed. |

