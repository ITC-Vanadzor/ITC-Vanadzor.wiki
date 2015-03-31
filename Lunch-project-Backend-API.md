status codes for response functions

1. logIn
    * 200 OK
    * 404 Not found
    * 500 Server error

2. getOrderList
    * 200 OK
    * 204 No content, OK
    * 401 Unauthorized
    * 404 Not found
    * 500 Server error

3. getPlaces
    * 200 OK
    * 404 Not found
    * 500 Server error

4. getProducts
    * 200 OK
    * 404 Not found
    * 500 Server error

5. addOrder
    * 200 OK
    * 401 Unauthorized
    * 403 Forbidden (place not supported)
    * 404 No found
    * 500 Server error

6. deleteOrder
    * 204 No content, OK
    * 401 Unauthorized
    * 403 Forbidden (time out)
    * 404 Not found
    * 500 Server error

7. getDistributors
    * 200 OK
    * 404 Not found
    * 500 Server error

    responce body [{"placeName":"","userName":""}]

8. becomeDistributor
    * 204 No content, OK
    * 401 Unauthorized
    * 409 Conflict
    * 500 Server error

9. getProducts
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

    responce body [{"product":"","count":""}]

10. getCustomers
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

    responce body [{"userID":"","userName":""}]

11. getOrders
    * 200 OK
    * 404 Not found
    * 500 Server error

    responce body [{"userID":"","product":"","count":""}]

12. logOut
    * 204 No content, OK
    * 404 Not found
    * 500 Server error