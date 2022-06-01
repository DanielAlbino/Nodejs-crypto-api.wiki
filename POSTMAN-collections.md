 # Postman Path Collection

This file has all the routes that the project is using.

 |     CRUD       |   Title                  |       PATH       | Params    |  Body                                              | Response                          |
 |----------------|--------------------------|------------------|-----------|----------------------------------------------------|-----------------------------------|
 |   **POST**     | Singin User              |  /sigin          |           | {username: string, password: string}               | {token: string, isAdmin: boolean} |
 |   **POST**     | Signout User             |  /siginout       |           | {token: string}                                    | {message: string}                 |
 |   **POST**     | Singup User              |  /siginup        |           | {name: string, username: string, password: string} | {message: string}          |
 |   **GET**      | Get User By ID           |  /user/:id       | id: int  | {token: string, isAdmin: boolean}                  | {id: int, name:string, username: string}                         |
 |   **PUT**      | Update user By ID        |  /user/:id       | id: int  | {token: string, isAdmin: boolean}                  | {message: string}                        |
 |   **DELETE**   | Delete user By username  |  /user/:username | unsername: string  | {token: string, isAdmin: boolean}                  |    {message: string}                     |
 |   **GET**      | Get Spread               |  /spread         |                    |                                                    | {spread: double}
 |   **PUT**      | Update Spread            |  /spread         |                    | {spread: double}
 |   **GET**      | Get Exchange Rate        |  /api/BTCUSD     |                    |                                                    | {id: string, symbol: string, name: string, current_price: int, marketcap: int, }

