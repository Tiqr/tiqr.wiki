When using the phone to login or enroll you can choose to have JSON responses instead of plain text. The json response will look like this:

## For login:

    {
        "responseCode": 1,
        "attemptsLeft": 3, // optional, this is only present when responseCode is 201 and the config is set to have a maximum number of attempts, this will tell you how many attempts are still left
        "duration": 5 // in minutes, optional, only present when responseCode is 204 (account blocked) and temporary blocks are enabled in the config
    }

### This is a list of all responseCodes for login and their meaning:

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


##For enrollment:

    {
        "responseCode": 1
    }

### This is a list of all responseCodes for enrollment and their meaning:

***
1    Enrollment ok
***
101  Enrollment error
***