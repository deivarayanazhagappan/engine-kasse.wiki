# Customer REST API:

The below REST URL's can be used to fetch the customers from the kasse engine.
All the queries to the engine looks for customer that matches (contains) the parameter.

Example: http://localhost:8080/customer/firstName?firstName=Alice

When the above url is executed, the engine looks for all the customers who has the firstname that contains "alice".

## GET Requests:

> Get All the customers

Example:

Request: http://localhost:8080/customer/all

Response: 

[

  {

    "id": "57b080e33019a50c14e6a317",  

    "referenceNumber": "123",  

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

  },

  {

    "id": "57b080e33019a50c14e6a318",

    "referenceNumber": "5432",

    "telephoneNumber": "857485",

    "email": "bob@dev.com",

    "street": "Barcelona street",

    "doorNumber": "98",

    "bellName": "Spaniard",

    "zipcode": "85749",

    "landmark": "Barcelona",

    "companyName": "Spaniard GmbH",

    "area": "Spain city",

    "secondaryTelephone": "8574962",

    "firstName": "Bob",

    "lastName": "Smith"

  }

]

> Get customers by id

Request: http://localhost:8080/customer/id?id=57b080e33019a50c14e6a317

Response:

{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

}

> GET customers by first name:

Request: http://localhost:8080/customer/firstName?firstName=Alice

Response:

{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

}

> GET customers by last name:

Request: http://localhost:8080/customer/firstName?lastName=Smith

Response:

{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"
}

> GET customers by street:

Request: http://localhost:8080/customer/street?street=Deutscher

Response:

{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

  }

> GET customers by telephone number:

Request: http://localhost:8080/customer/telephoneNumber?telephoneNumber=123

Response:
{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

}

> GET customers by postal code:

Request: http://localhost:8080/customer/zipcode?zipcode=685

Response:

{

    "id": "57b080e33019a50c14e6a317",

    "referenceNumber": "123",

    "telephoneNumber": "12345",

    "email": "kasse@dev.com",

    "street": "Deutscher stasse",

    "doorNumber": "56",

    "bellName": "Deutscher",

    "zipcode": "956856",

    "landmark": "Berlin wall",

    "companyName": "Kasse GmbH",

    "area": "Berlin Sued",

    "secondaryTelephone": "54859",

    "firstName": "Alice",

    "lastName": "Smith"

}

