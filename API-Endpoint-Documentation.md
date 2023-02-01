# API Methods


## SignIn
The API endpoint for signing in is located at https://www.united.com/api/user/signIn. The endpoint supports POST method only.
Request Headers:

    User-Agent: The User-Agent header is a string identifying the client software and version, and possibly information on the client's operating system, device or CPU. In this case, it's "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0".
    Accept: The Accept header is used to specify the acceptable content types for a request. In this case, the acceptable content type is application/json.
    Accept-Language: The Accept-Language header is used to specify the preferred language of the response. In this case, it's en-US.
    Content-Type: The Content-Type header is used to specify the media type of the request body. In this case, it's application/json.
    X-Authorization-api: The X-Authorization-api header is used for authorization purposes. The value is a bearer token.
    Sec-Fetch-Dest, Sec-Fetch-Mode, Sec-Fetch-Site: These headers are related to security and fetch API and are used to specify the mode and site of the request.

Request Body:

The request body is a JSON object with the following properties:

    username: The username to be used for sign in.
    password: The password to be used for sign in.
    toPersist: A boolean value indicating if the session should be persisted.
Credentials:

The credentials option is set to include, which means that cookies will be included in the request.
Mode:

The mode option is set to cors, which stands for Cross-Origin Resource Sharing and is used to specify the mode of the request.

```async function signIn(username, password, persist) {
  const headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0",
    "Accept": "application/json",
    "Accept-Language": "en-US",
    "Content-Type": "application/json",
    "X-Authorization-api": "TOKEN"
    "Sec-Fetch-Dest": "empty",
    "Sec-Fetch-Mode": "cors",
    "Sec-Fetch-Site": "same-origin"
  };

  const body = JSON.stringify({
    username: btoa(username),
    password: password,
    toPersist: persist
  });

  const response = await fetch("https://www.united.com/api/user/signIn", {
    credentials: "include",
    headers: headers,
    referrer: "https://www.united.com/en/us",
    body: body,
    method: "POST",
    mode: "cors"
  });

  return await response.json();
}
```
This endpoint accepts an old token saved as a cookie and returns a new token needed to use the API.


## Validate

This endpoint is used to validate an API token.
Request

    Method: GET
    URL: https://www.united.com/api/token/validate
    Headers:
        User-Agent: User agent of the client making the request
        Accept: Type of data that the client is expecting in response (e.g. application/json)
        Accept-Language: Language preference of the client
        X-Authorization-api: API token to be validated)
        Sec-Fetch-Dest: The type of request being made (e.g. empty)
        Sec-Fetch-Mode: Mode of request (e.g. cors)
        Sec-Fetch-Site: The site of the request (e.g. same-origin)
    Credentials: include
    Referrer: https://www.united.com/en/us/?sqcheck=true
    Body: None

Response

    The response of this endpoint would contain information about the validity of the API token.
    e.g:{"data":null,"valid":true,"TokenExpiration":"3598.1294724"}

## GetAccountInfo
API Endpoint Documentation:

GET https://www.united.com/api/user/accountStatus

This endpoint retrieves the account status information of the user.

Headers:

    User-Agent: The user agent of the client making the request.
    Accept: The expected response format is JSON.
    Accept-Language: The language preference of the client.
    X-Authorization-api: A bearer token used for authorization.
    Sec-Fetch-Dest: Indicates the type of resource requested.
    Sec-Fetch-Mode: Indicates the mode in which the resource will be requested.
    Sec-Fetch-Site: Indicates the origin of the resource.

Referrer: https://www.united.com/en/us/myunited

Method: GET

Function to send the fetch request:
```async function getAccountStatus() {
    const response = await fetch("https://www.united.com/api/user/accountStatus", {
        "credentials": "include",
        "headers": {
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0",
            "Accept": "application/json",
            "Accept-Language": "en-US",
            "X-Authorization-api": "bearer Token"
            "Sec-Fetch-Dest": "empty",
            "Sec-Fetch-Mode": "cors",
            "Sec-Fetch-Site": "same-origin"
        },
        "referrer": "https://www.united.com/en/us/myunited",
        "method": "GET",
        "mode": "cors"
    });
    return await response.json();
}
```
## Fetch Flights
Request

    Method: POST
    Endpoint URL: https://www.united.com/api/flight/FetchFlights
    Request Body: JSON string representing the search parameters (e.g. origin, destination, departure date, etc.)

Headers

    User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0
    Accept: application/json
    Accept-Language: en-US
    Content-Type: application/json
    X-Authorization-api: bearer ilv/H6NRiiwggMR9Db4bE+n86/SndPRqNCkDxRGHkgckzg6bjbk9ILU8zPKaZSJHg3+yAy8+vL2AmZ2pS35Vtd6S2LSqLgEGlXoVNeB2ZOSwunW6GWrIBN09fcI8xrm6vpcQqMbVbIADcMybc8K606FP9FFjsJa9OcK7ahPF26rCePnlm9XJrIfOiH3/Nbv1
    Sec-Fetch-Dest: empty
    Sec-Fetch-Mode: cors
    Sec-Fetch-Site: same-origin

Response

    200 OK: The request was successful and returns flight information based on the search parameters.

```const fetchFlights = async (origin, destination, departDate) => {
  const API_URL = "https://www.united.com/api/flight/FetchFlights";
  const bearerToken = "ilv/H6NRiiwggMR9Db4bE+n86/SndPRqNCkDxRGHkgckzg6bjbk9ILU8zPKaZSJHg3+yAy8+vL2AmZ2pS35Vtd6S2LSqLgEGlXoVNeB2ZOSwunW6GWrIBN09fcI8xrm6vpcQqMbVbIADcMybc8K606FP9FFjsJa9OcK7ahPF26rCePnlm9XJrIfOiH3/Nbv1";
  const headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0",
    "Accept": "application/json",
    "Accept-Language": "en-US",
    "Content-Type": "application/json",
    "X-Authorization-api": `bearer ${bearerToken}`,
    "Sec-Fetch-Dest": "empty",
    "Sec-Fetch-Mode": "cors",
    "Sec-Fetch-Site": "same-origin"
  };
  const referrer = "https://www.united.com/en/us/fsr/choose-flights";
  const body = JSON.stringify({
    SearchTypeSelection: 2,
    SortType: "bestmatches",
    SortTypeDescending: false,
    Trips: [{
      Origin: origin,
      Destination: destination,
      DepartDate: departDate,
      Index: 1,
      TripIndex: 1,
      SearchRadiusMilesOrigin: "..."
    }]
  });
  const options = {
    credentials: "include",
    headers,
    referrer,
    body,
    method: "POST",
    mode: "cors"
  };
  
  try {
    const response = await fetch(API_URL, options);
    const data = await response.json();
    return data;
  } catch (error) {
    console.error(error);
    return error;
  }
};
```

The header information in the body of the request specifies various properties of the request being sent to the server. Some of these properties include:

    Request method: POST
    Request URI: /api/flight/FetchFlights
    HTTP protocol version: HTTP/2
    Host: [www.united.com](http://www.united.com/)
    User-Agent: a string indicating the client software and operating system being used to make the request
    Accept: application/json
    Accept-Language: en-US
    Accept-Encoding: gzip, deflate, br
    Content-Type: application/json
    Content-Length: 1162
    Referer: the URL of the page that linked to the requested URL
    X-Authorization-api: (empty value)
    Origin: https://www.united.com/
    Connection: keep-alive
    Various cookies (bm_sz, newHP, akacd_NS_AB, etc.) that may be used for tracking, authentication, or personalization purposes.



