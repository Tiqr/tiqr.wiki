Tiqr has a server side that takes care of the login and enrollment for the app. Depending on the version that you use it will return the response in either plain text or JSON. The version is determined by this header:

    X-TIQR-Protocol-Version: 2 // if this value is 1 or if the header is omitted plain text responses will be send

## Login

### Input parameters:

    sessionKey    The phone will post a session key, this should be passed to this method in order for the server to unlock the user's browser session.
    userId        The userid of the user that should be authenticated
    response      The response to the challenge that the phone has posted.

### Output:

    {
        "responseCode": 1,
        "attemptsLeft": 3, // optional, this is only present when responseCode is 201 and the config is set to have a maximum number of attempts, this will tell you how many attempts are still left
        "duration": 5 // in minutes, optional, only present when responseCode is 204 (account blocked) and temporary blocks are enabled in the config
    }

### List of all responseCodes for login and their meaning

***
1    Login ok
***
200  Login error, unknown
***
201  Invalid response, user may not be known or username/password combination is invalid
***
202  Invalid request
***
203  Invalid challenge
***
204  Account blocked, this could be temporary and therefore duration could be part of the response as well
***  

## Enrollment metadata

### Input parameters

    key    Token that was generated at the start of the enrollment process and was retrieved using the QR code

### Output

    {
        "service": {
            "displayName": "Tiqr", // display name of the service, from the configuration
            "identifier": "tiqr", // service identifier, from the configuration
            "logoUrl": "http://", // logo url as configured in the configuration
            "infoUrl": "http://", // info url as configured in the configuration
            "authenticationUrl": "", // the url for authentication
            "ocraSuite": "", // the OCRA suite as configured in the configuration
            "enrollmentUrl": "" // the url for enrollment
        },
        "identity": {
            "identifier": 1, // user id
            "displayName": "John Doe" // user display name
        }
    }    

## Enrollment

### Input parameters

    key       Token that was generated at the start of the enrollment process and was retrieved using the QR code
    secret    The generated secret

### Output

    {
        "responseCode": 1
    }

### List of all responseCodes for enrollment and their meaning

***
1    Enrollment ok
***
101  Enrollment error
***