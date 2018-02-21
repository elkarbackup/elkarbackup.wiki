# Rest API proposal

## Users
|  Method     |   Path                                |  Description                       |
|-------------|---------------------------------------|------------------------------------|
|  GET        | /users/                               | Get users                          |
|  GET        | /user/{username}                      | Get user by username               |
|  PUT        | /user/{username]                      | Update user by username            |
|  POST       | /user/{username}                      | Add a new user                     |

## Clients
|  Method     |   Path                                |  Description                       |
|-------------|---------------------------------------|....................................|
|  GET        | /clients/                             | Get clients                        |
|  GET        | /client/{idClient}                    | Get client by clientId             |

## Jobs
|  Method     |   Path                             |
|-------------|------------------------------------|
|  POST       | /client/{idClient}/job/{idJob}/run |

## Policies
## Scripts