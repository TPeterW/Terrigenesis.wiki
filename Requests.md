Connection
----
**/estabcon**
* Method: POST
* Authentication: Basic Auth
* Establish connection
* Body Parameters (`x-www-form-encoded`): []
* Response: {Status: `int`, Token: `string`}

**/closecon**
* Method: GET
* Authentication: Basic Auth
* Close connection
* Query Parameters: [token: `string`]
* Response: {Status: `int`, Message: `string`}

Directory
----
**/pwd**
* Method: GET
* Authentication: Basic Auth
* Close connection
* Query Parameters: [token: `string`]
* Response: {Status: `int`, CWD: `string`]


File
----