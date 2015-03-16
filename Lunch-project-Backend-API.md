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
    * 204 No content, OK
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

10. getOrders
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

11. getOrders
    * 200 OK
    * 204 No content, OK
    * 404 Not found
    * 500 Server error

12. logOut
    * 204 No content, OK
    * 404 Not found
    * 500 Server error