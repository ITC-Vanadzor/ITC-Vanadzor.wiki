status codes for response functions

1. logIn
> JSON request: "{"email": "karen@gmail.com", "password": "karen"}" 
***
> JSON response: "{"sessionId": 2}"
    * 200 OK
    * 404 Not found
    * 500 Server error

2. getOrderList
> JSON request: "{"sessionId": 2}"
***
> JSON response: "[{"orderId":1, "placeId":1, "placeName":"Valod", "productId":1, "productName":"qyabab", "count":1, "stautus":"TODO"}, ...]"
    * 200 OK
    * 204 No content, OK
    * 401 Unauthorized
    * 404 Not found
    * 500 Server error

3. getPlaces
> JSON request: 
***
> JSON response:  "[{"placeId":1,"placeName":"Tashir"},...]"

    * 200 OK
    * 404 Not found
    * 500 Server error

4. getProducts
> JSON request: "{"placeId":"2", "inputStr":"ttv"}"
***
> JSON response: "[{"productId":1, "productName":"qyabab"}...]"
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

5. addOrder
>JSON request: "{"sessionId":"2","placeId":"14","productId":"1","count":"2"}"
***
>JSON response:  "{"orderId":1}"
    * 200 OK
    * 401 Unauthorized
    * 403 Forbidden (place not supported)
    * 404 No found
    * 500 Server error

6. deleteOrder
>JSON request: "{"sessionId":"2","orderId":"14"}"
***
>JSON response:  
    * 204 No content, OK
    * 401 Unauthorized
    * 403 Forbidden (time out)
    * 404 Not found
    * 500 Server error

7. getDistributors
>JSON request: 
***
>JSON response:  "[{"placeId":1, "placeName":"Tashir","nameId":1, "name":"Hrach"},...]"
    * 200 OK
    * 404 Not found
    * 500 Server error

8. becomeDistributor
>JSON request: "{"sessionId":"2","placeId":"14"}"
***
>JSON response: 
    * 204 No content, OK
    * 401 Unauthorized
    * 409 Conflict
    * 500 Server error

9. getProducts 
>JSON request: "{"placeId":"2"}"
***
>JSON response:  "[{"productName":"qyabab","productId":1,"count":1}, ...]"
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

10. getCustomers
>JSON request: "{"placeId":1}"
***
>JSON response: "[{"userId":1,"userName":"Hrach"}, ...]" 
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

11. getOrders
>JSON request: {"placeId":1, "userId":2}
***
>JSON response: "[{"productName":"qyabab","count":1}, ...]" 
    * 200 OK
    * 404 Not found
    * 500 Server error

12. logOut
>JSON request: "{"sessionId": "2"}"
***
>JSON response: 
    * 204 No content, OK
    * 404 Not found
    * 500 Server error