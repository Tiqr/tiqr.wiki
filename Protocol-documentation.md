# Introduction
This document describes the Tiqr protocol between Tiqr clients and servers. Each step in the process is documented from the view of the server and from the client. If you're implementing a Tiqr server, you will want to adhere to the server side of the protocol. If you're developing a client, you will want to know what to send to the server.

# General information

## Versioning

There have been 2 major versions of the Tiqr protocol. The first, from the initial prototype, was a simple, ASCII based protocol that exchanged simple responses such as 'OK'. As the Tiqr system got more features, we needed the ability to add more data to various responses, so we eventually switched to JSON based messages. 

This was done in a backward compatible way: servers include a version indicator in their QR code and version headers in their responses, so that clients know what the max version is the server supports. Clients include a version header in their request, to indicate the maximum version a client understands.

The protocol to be used is the minimum of the two; e.g. if both client and server advertise version 2, then version 2 will be used for response formatting. If one of the 2 advertises version 1, then version 1 (ascii) will be used.

Example of the version header:

``X-TIQR-Protocol-Version: 2``

When implementing a server or a client, always include this header in any request or response.

# Enrollment protocol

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
