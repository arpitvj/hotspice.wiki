Hotspice APIs

Hot Spice is a on demand food ordering startup. They have an Android App for customers and a webapp interface for the operations team. This module provides required APIs for all the necessary operations needed for B2C/Operations use cases.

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

        Description: This API is used for adding Dishes to Categories.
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

        Description: This API is used for listing all the orders.
        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Response:
        [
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
           "status": "PREPARING",
           "statusCode": "1",
           "placedAt": 1492340289289
         }
         ]


7.) /orders?status={statusCode}&sort={sortField}&sortDirection={sortDirection}

        Description: This API is also used for listing all the orders but has additional features. We can filter orders based on "Status" and sort the orders based on any field in asc/desc order.
        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML

| Param        | Values           |
| ------------------- |:------------------------|
|   statusCode   | 0 - PLACED, 1 - PREPARING, 2 - DISPATCHED, 3 - DELIVERED, 4 - FULFILLED|
|   sortField   | placedAt, status etc.|
|   sortDirection   | A - Ascending, D - Descending |

        Sample Response:
        [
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
           "status": "PREPARING",
           "statusCode": "1",
           "placedAt": 1492340289289
         }
         ]


  8.) /orders

        Description: This API is used for placing a new oder. This API can be used to update the existing order as well.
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


   9.) /orders/{customerOrderId}/status/{statusCode}
        
        Description: This API is used for updating the status of the order.
        Method: PUT
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Request:
        /orders/58f34e41c039b962b5057b46/status/1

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
        "status": "PREPARING",
        "statusCode": null,
        "placedAt": 1492340289289
     }


   10.) /orders/{customerOrderId}
        
        Description: This API is used for getting the order detail of a particular order.
        Method: GET
        Request Type: JSON/XML
        Response Type: JSON/XML

        Sample Request:
        {
         "id":"2",
         "token":"ba8e64c7-34af-46a0-887e-e51ccfdf3ddd",
         "newPassword":"Welcome@156"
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
       "status": "PREPARING",
       "statusCode": null,
       "placedAt": 1492340289289
     }
