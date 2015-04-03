status codes for response functions

1. logIn
> JSON request: {"email": "karen@gmail.com", "password": "karen"} 
***
> JSON response: {"sessionId": "2"}
    * 200 OK
    * 404 Not found
    * 500 Server error

2. getOrderList
> JSON request: {"sessionId": "2"}
***
> JSON response: TODO  
    * 200 OK
    * 204 No content, OK
    * 401 Unauthorized
    * 404 Not found
    * 500 Server error

3. getPlaces
> JSON request: 
***
> JSON response:  [{"placeId":1,"placeName":"Tashir"},{"placeId":2,"placeName":"Smile"},{"placeId":3,"placeName":"Lav Tex"},{"placeId":4,"placeName":"Hamov Patar"},{"placeId":5,"placeName":"Tutto Pizza"},{"placeId":6,"placeName":"Bistro"}]

    * 200 OK
    * 404 Not found
    * 500 Server error

4. getProducts
> JSON request: {"placeId":"2", "inputStr":"ttv"}
***
> JSON response: TODO 
    * 200 OK
    * 404 Not found
    * 500 Server error

5. addOrder
>JSON request: {"sessionId":"2","placeId":"14","productId":"1","count":"2"}
***
>JSON response:  TODO
    * 200 OK
    * 401 Unauthorized
    * 403 Forbidden (place not supported)
    * 404 No found
    * 500 Server error

6. deleteOrder
>JSON request: {"sessionId":"2","orderId":"14"}
***
>JSON response:  TODO
    * 204 No content, OK
    * 401 Unauthorized
    * 403 Forbidden (time out)
    * 404 Not found
    * 500 Server error

7. getDistributors
>JSON request: 
***
>JSON response:  [{"placeName":"","userName":""}]
    * 200 OK
    * 404 Not found
    * 500 Server error

8. becomeDistributor
>JSON request: {"sessionId":"2","placeId":"14"}
***
>JSON response:  TODO
    * 204 No content, OK
    * 401 Unauthorized
    * 409 Conflict
    * 500 Server error

9. getProducts 
>JSON request: {"placeId":"2"}
***
>JSON response:  [{"productName":"","count":""}]
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

10. getCustomers
>JSON request: TODO
***
>JSON response: [{"userId":"","userName":""}] 
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

11. getOrders
>JSON request: {"sessionId": "2"}
***
>JSON response: [{"productName":"","count":""}] 
    * 200 OK
    * 404 Not found
    * 500 Server error

12. logOut
>JSON request: {"sessionId": "2"}
***
>JSON response:  TODO
    * 204 No content, OK
    * 404 Not found
    * 500 Server error