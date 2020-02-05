##  GET /locations?location=name
This endpoint will return a list of possible locations that the user may write. It will work as a predictive search for the frontend.

Only search locations in our database. We have simulated a registry of 500 rooms spread over 100 locations around Madrid.
We have done this creating random latitudes and longitudes near to Madrid and using reverse Geocode to stock the street name. Our objective with that is to achieve the following points:

- Stock ONLY the locations registered by the users. 
- By limiting it to the area of ​​Madrid, we can implement an endpoint that returns the rooms to us in locations near the given location, calculating a range with the bounds. If we covered more territory, it would be less efficient to test.

### Fields
    String : location -> Can't be blank. This field gets the text for the location autofill
> https://dragonsapi.herokuapp.com/api/v1/locations?location=mad

***
