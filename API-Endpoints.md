## DATABASE SCHEMA
![Database schema for Gloom](https://i.imgur.com/ZBqX4dj.png)

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": ["Unauthorized"],
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "message": "Current user does not have <action> rights",
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /auth
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "username": "demo",
        "email": "demo@aa.io",
        "dashboardImage": "http://imagehost.com/id.jpg"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "email": "demo@aa.io",
        "password": "password"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": {
            "email": "Email provided not found.",
            "password": "Password was incorrect.",
            "password": "No such user exists."
        }
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "username": "demo",
        "email": "demo@aa.io",
        "dashboardImage": "http://imagehost.com/id.jpg"
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": {
            "email": "This field is required.",
            "password": "This field is required."
        }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "username": "demo",
        "email": "demo@aa.io",
        "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "username": "demo",
        "email": "demo@aa.io",
        "dashboardImage": null
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": {
            "email": "Email address is already in use."
        }
	}
    ```

* Error response: User already exists with the specified username
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": {
            "username": "Username address is already in use."
        }
	}
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	    "errors": {
            "username": "This field is required.",
            "firstName": "This field is required.",
            "lastName": "This field is required.",
            "email": "This field is required.",
            "password": "This field is required."
	    }
	}
    ```

## PAGES

### Get all of the current user's pages

Returns all the pages that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/pages
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Pages": [
            {
                "id": 1,
                "userId": 1,
                "notebookId": 1,
                "bookmarked": false,
                "title": "Intro to Arrays",
                "content": "A long string explaining arrays.",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "Tags": [
                    "javascript",
                    "intro",
                    "arrays"
                ]
            }
        ]
    }
    ```

### Get all of the pages in a notebook

Returns all the pages that belong to a notebook, that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/notebooks/:notebookId/pages
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Pages": [
            {
                "id": 1,
                "userId": 1,
                "notebookId": 1,
                "bookmarked": false,
                "title": "Intro to Arrays",
                "content": "A long string explaining arrays.",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "Tags": [
                    "javascript",
                    "intro",
                    "arrays"
                ]
            }
        ]
    }
    ```

* Errors:
  * Notebook not found: 404

### Create a page

Create a page for the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: POST
  * URL: /api/notebooks/:notebookId/pages
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 2,
        "userId": 1,
        "notebookId": 1,
        "bookmarked": false,
        "title": "Untitled",
        "content": "",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36",
        "Tags": []
    }
    ```

* Errors:
  * Notebook not found: 404
  * Invalid data: 400

### Edit a page

Edit a page created by the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: PUT
  * URL: /api/pages/:pageId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "title": "Intro to Recursion",
        "content": "A long string explaining recursion.",
        "bookmarked": false
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 2,
        "userId": 1,
        "notebookId": 1,
        "bookmarked": false,
        "title": "Intro to Recursion",
        "content": "A long string explaining recursion.",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 18:24:17",
        "Tags": []
    }
    ```

* Errors:
  * Page not found: 404
  * Invalid data: 400

### Delete a page

Delete a page created by the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: DELETE
  * URL: /api/pages/:pageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully deleted"
    }
    ```

* Errors:
  * Page not found: 404

## NOTEBOOKS

### Get all of the current user's notebooks

Returns all the notebooks that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/notebooks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Notebooks": [
            {
                "id": 1,
                "userId": 1,
                "name": "JavaScript Fundamentals",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36"
            }
        ]
    }
    ```

* Errors:
  * User not found: 404

### Create a notebook

Create a notebook that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: POST
  * URL: /api/notebooks
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "name": "JavaScript Fundamentals",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Errors:
  * Invalid data: 400

### Edit a notebook

Edit a notebook that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: PUT
  * URL: /api/notebooks/:notebookId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "name": "Intermediate JavaScript"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "name": "Intermediate JavaScript",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 18:24:17"
    }
    ```

* Errors:
  * Notebook not found: 404
  * Invalid data: 400

### Delete a notebook

Delete a notebook that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: DELETE
  * URL: /api/notebooks/:notebookId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully deleted"
    }
    ```

* Errors:
  * Notebook not found: 404

## TAGS

### Get all of the current user's tags

Returns all the tags that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/tags
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Tags": [
            {
                "id": 1,
                "userId": 1,
                "name": "javascript"
            },
            {
                "id": 2,
                "userId": 1,
                "name": "intro"
            },
            {
                "id": 3,
                "userId": 1,
                "name": "arrays"
            }
        ]
    }
    ```

### Create a tag

Create a tag that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: POST
  * URL: /api/tags
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "name": "python"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 4,
        "userId": 1,
        "name": "python",
    }
    ```

* Errors:
  * Invalid data: 400

### Delete a tag

Delete a tag that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: DELETE
  * URL: /api/tags/:tagId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully deleted"
    }
    ```

* Errors:
  * Tag not found: 404

### Get all of the pages that belong to a tag

Returns all the pages that belong to a specific tag, that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/tags/:tagId/pages
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Pages": [
            {
                "id": 1,
                "userId": 1,
                "notebookId": 1,
                "bookmarked": false,
                "title": "Intro to Arrays",
                "content": "A long string explaining arrays.",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36",
                "Tags": [
                    "javascript",
                    "intro",
                    "arrays"
                ]
            }
        ]
    }
    ```

* Errors:
  * Tag not found: 404

### Add a tag to a page

Add a tag to a page, specified by id, that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: POST
  * URL: /api/pages/:pageId/tags/:tagId
  * Body: none

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully added"
    }
    ```

* Errors:
  * Page not found: 404
  * Tag not found: 404

### Remove a tag from a page

Remove a tag from a page, specified by id, that belongs to the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: DELETE
  * URL: /api/pages/:pageId/tags/:tagId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully removed"
    }
    ```

* Errors:
  * Page not found: 404
  * Tag not found: 404

## TASKS

### Get all of the current user's tasks

Returns all the tasks that the current user has made.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/tasks
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "DueDate": [
            {
                "id": 1,
                "userId": 1,
                "content": "Learn recursion",
                "complete": false,
                "dueDate": "2021-11-21 20:39:36",
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36"
            }
        ],
        "NoDueDate": [
            {
                "id": 2,
                "userId": 1,
                "content": "Learn more recursion",
                "complete": false,
                "dueDate": null,
                "createdAt": "2021-11-19 20:39:36",
                "updatedAt": "2021-11-19 20:39:36"
            }
        ]
    }
    ```

### Create a task

Create a task for the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: POST
  * URL: /api/tasks
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "content": "Learn recursion",
        "dueDate": "2021-11-21 20:39:36"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "content": "Learn recursion",
        "complete": false,
        "dueDate": "2021-11-21 20:39:36",
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Errors:
  * Invalid data: 400

### Edit a task

Edit a task for the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: PUT
  * URL: /api/tasks/:taskId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "content": "Learn recursion again",
        "dueDate": "2021-11-24 20:39:36",
        "complete": false
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "content": "Learn recursion again",
        "dueDate": "2021-11-24 20:39:36",
        "complete": false,
        "createdAt": "2021-11-19 20:39:36",
        "updatedAt": "2021-11-20 20:39:36"
    }
    ```

* Errors:
  * Task not found: 404
  * Invalid data: 400

### Delete a task

Delete a task of the current user.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: DELETE
  * URL: /api/tasks/:taskId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "status": "Successfully deleted"
    }
    ```

* Errors:
  * Task not found: 404

## SCRATCHPADS

### Get the current user's scratchpad

Returns the current user's scratchpad.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: GET
  * URL: /api/scratchpads
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "content": "Learn more recursion",
        "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Errors:
  * Scratchpad not found: 404

### Edit scratchpad

Make an edit to a user's scratchpad.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: PUT
  * URL: /api/scratchpads/:scratchpadId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "content": "y = mx + b"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "userId": 1,
        "content": "y = mx + b",
        "updatedAt": "2021-11-20 20:39:36"
    }
    ```

* Errors:
  * Scratchpad not found: 404
  * Invalid data: 400

## DASHBOARD

### Change dashboard image

Change a user's dashboard image.

* Require Authentication: true
* Require Authorization: true
* Request
  * Method: PUT
  * URL: /users/dashboard
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "dashboardImage": "http://imagehost.com/id.jpg"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "id": 1,
        "username": "demo",
        "email": "demo@aa.io",
        "dashboardImage": "http://imagehost.com/id.jpg"
    }
    ```

* Errors:
  * Invalid data: 400
