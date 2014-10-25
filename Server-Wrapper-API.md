This standardizes server application deployment and management.  The following API will be implemented in Python. Feel free to write other implementations, just let us know and we will make sure your library is added to the list.

~~__This is *NOT* ready for use.  The API spec is still very much in flux and is being worked on.  This message will be deleted once the spec is complete and development has started on the Python library__~~

__The API is now under development [here](https://github.com/Gamocosm/AppApi).  The API Spec is still being tweaked, but it is much more defined/stable now. There will be no more big changes, but small things such as get and post parameters may change or be added in.  This message will be deleted when the API implementation is complete.  Help is more than welcome!__

Known Implementations
---------------------
None currently. We will have one in development shortly :)

API Documentation
=================
This API is how Gamocosm communicates to the servers it manages.  It is still being defined so if you have any good ideas / input they are very welcome!

Basic Points
------------
*   The API is [RESTful](http://en.wikipedia.org/wiki/Representational_state_transfer)
*   The API is [UTF-8 Encoded](http://www.utf-8.com/)
*   All API calls return [JSON Objects](http://json.org/)



All API calls will be issued to the root of the server which is being managed.  For example, if a server application is running at IP `10.0.0.100`then all the following API calls will be issued to `10.0.0.100/foo`.  All API calls also include a query parameter of `?key=secure_key`

### Response Payload
The response payload is the basic object that all API Calls must return.  If they do not return an object of this form the request will be invalid and fail.  
Some special API calls do not return the normal Response Payload. In these cases __no__ JSON is returned, instead the response contains raw data.  

For the sake of clarity in the API specification all calls will either return the Response Payload or raw data.  Anything else is considered invalid.

All fields are required.
```javascript
{
    "version" : 1,  // The Server Wrapper API Major version
    "error" : null,  // An error message or null
    "data" : {
        // Anything specific to the API call is encapsulated here
    },
    "status_code" : 200 // HTTP Status Code
}
```

About Errors
------------
The API Uses error slugs.  A slug is short, descriptive string all lowercase seperated by hiphens.  For example `'invalid-input'` is a proper error slug.

The return message has the status_code in two places.  The HTTP packet has a proper status code header and the return JSON has a status_code field

API Endpoints
=============
For the sake of simplicity all of the following documentation will only show contents of the `"data"` object.

The following is an example api documentation specification that should be copied when adding new api calls.

/example
--------
Describe the basic function of the API call in a few sentenses.

#### URI Query Options 
*   __Option1__=`example data`
    -   Required (only if it is absolutely required)
    -   Other Notes
Or None. if there are no options

#### POST Parameters
*   __Option1__: `example data`
    -   Required (only if it is absolutely required)
    -   Other Notes
Or None. if there are no options

#### Return Data
```javascript
{
    // example of "data" JSON object that the call returns
}
```

[GET]
=====
/
-----
Returns basic information about the wrapper and application.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
```javascript
{
    "wrapper_version" : 1,
    "pid" : 1234,
}
```

/file
-----
Returns the contents of a file on the system. If the path is a folder, it will be zipped and returned as binary data.  For security reasons, the file location will be relative to the working directory of the server wrapper.

#### URI Query Options                             
*   __path__= `/path/to/file`
    -   Required
    -   Path is always relative, even if leading `/` is included

#### POST Parameters
None.

#### Return Data
Raw File Data

/ls
---
Returns an array of files & folders in the given path

#### URI Query Options 
*   __path__= `/path/to/file`
    -   Required
    -   Path is always relative, even if leading `/` is included

#### POST Parameters
None.

#### Return Data
```javascript
{
    "files" : [],
    "folders" : []
}
```

/actions
--------
Returns a JSON object of other API calls.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
`action_name` is the URI location __/action_name__.
```javascript
[
    {
        "action_name" : {
            "name" : "Display Name for Action",
            "description" : "Descriptive text for action",
            "method" : "GET" | "POST" | "PUT" | "DELETE",
            "options" : [
                "option_1" : {
                    "name" : "Display Name for Option"
                    "type" : "string" | "boolean" | "integer",
                    "required" : true | false,
                    "default" : "default value"
                }
            ]
        }
    },
    ...
]
```

[POST]
======
/start
------
Starts the server program that is being managed. Returns a pid and a return code.  The return code is 0 for success.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
```javascript
{
    "pid" : 1234,
    "return_code" : 0
}
```

/stop
-----
Stopps the server program that is being managed. Returns a return code.  The return code is 0 for success.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
```javascript
{
    "return_code" : 0
}
```

/restart
--------
Restarts the server program that is being managed. Returns a pid and a return code.  The return code is 0 for success.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
```javascript
{
    "pid" : 1234,
    "return_code" : 0
}
```

/update
-------
Updates the server wrapper. Returns just a base successful message with an empty data field.

#### URI Query Options 
None.

#### POST Parameters
None.

#### Return Data
```javascript
{ }
```

[PUT]
=====
/file
-----
Writes the body payload to a file on the system.  For security reasons, the file location will be relative to the working directory of the server wrapper. Returns the path of the file and the new size in bytes.

#### URI Query Options 
*   __path__= `/path/to/file`
    -   Required
    -   Path is always relative, even if leading `/` is included
*   __binary__= `true` | `false`
    -   Optional
    -   Defaults to `false`.
    -   If `true`, interprets file contents in base64, writes the file contents in binary
*   __unzip__= `true` | `false`
    -   Optional
    -   Defaults to `false`
    -   If `true`, the uploaded file will be unzipped in place.

#### POST Parameters
Raw File Data.

#### Return Data
```javascript
{
    "path" : "/path/to/file"
    "size" : 1234
}
```

[DELETE]
========
/file
-----
Deletes a file on the system.  For security reasons, the file location will be relative to the working directory of the server wrapper.

#### URI Query Options
*   __path__= `/path/to/file`
    -   Required
    -   Path is always relative, even if leading `/` is included

#### POST Parameters
None.

#### Return Data
```javascript
{ }
```