# API Design Notes

This README is a simple learning guide for API design.
It explains the ideas behind API design in plain language, then shows small code examples so the concepts feel concrete.

<a id="top"></a>

## Quick Navigation

<a href="#1-what-is-an-api" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">API Basics</a>
<a href="#2-what-is-api-design" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">API Design</a>
<a href="#3-the-basic-parts-of-an-api-request" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Requests</a>
<a href="#4-resources-and-endpoints" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Resources</a>
<a href="#5-http-methods" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Methods</a>
<a href="#7-request-and-response" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Response Flow</a>
<a href="#8-status-codes" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Status Codes</a>
<a href="#9-json-data" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">JSON</a>
<a href="#10-designing-good-data-shapes" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Data Shapes</a>
<a href="#11-naming-rules" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Naming</a>
<a href="#12-creating-reading-updating-deleting" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">CRUD</a>
<a href="#13-query-parameters" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Query Params</a>
<a href="#14-filtering-sorting-and-pagination" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Filtering</a>
<a href="#15-request-body" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Body</a>
<a href="#16-validation" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Validation</a>
<a href="#17-error-design" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Errors</a>
<a href="#18-authentication-and-authorization" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Auth</a>
<a href="#19-idempotency" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Idempotency</a>
<a href="#20-versioning" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Versioning</a>
<a href="#21-backward-compatibility" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Compatibility</a>
<a href="#22-rate-limiting" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Rate Limits</a>
<a href="#23-caching" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Caching</a>
<a href="#24-consistency-rules" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Consistency</a>
<a href="#25-a-small-example-api" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Example API</a>
<a href="#26-example-in-javascript-using-fetch" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Fetch</a>
<a href="#27-example-in-curl" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">cURL</a>
<a href="#28-openapi-and-documentation" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">OpenAPI</a>
<a href="#29-design-checklist" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Checklist</a>
<a href="#30-common-mistakes" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Mistakes</a>
<a href="#31-simple-mental-model" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Mental Model</a>
<a href="#32-final-summary" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Summary</a>
<a href="#33-short-practice-ideas" style="display:inline-block;padding:6px 12px;margin:4px 6px 4px 0;border:1px solid #999;border-radius:999px;text-decoration:none;">Practice</a>

---

## 1. What is an API?

API means **Application Programming Interface**.
In simple words, an API is a way for one software program to talk to another software program.

Think of it like a restaurant:
- The customer is the client app.
- The waiter is the API.
- The kitchen is the server or backend.
- The menu is the list of things the API can do.

The client does not need to know how the kitchen works.
It only needs to know what it can ask for and what kind of answer it will get.

### Why APIs exist
APIs let different systems work together.
They help you:
- reuse data and logic
- separate frontend and backend
- connect mobile apps, web apps, and third-party services
- make software easier to maintain

---

## 2. What is API design?

API design is the process of deciding:
- what actions the API should support
- what the URLs should look like
- what data should be sent
- what data should come back
- how errors should be handled
- how the API should stay easy to use over time

A good API feels predictable.
A bad API makes people guess.

Good API design is about **clarity, consistency, and simplicity**.

---

## 3. The basic parts of an API request

A request is what the client sends to the API.
A request usually contains:
- **HTTP method**: tells the action, such as GET or POST
- **URL / endpoint**: tells which resource to access
- **headers**: extra metadata, such as authentication info
- **query parameters**: optional values in the URL
- **body**: the main data being sent, usually in JSON

Example:

```http
GET /users/42?include=orders HTTP/1.1
Host: api.example.com
Authorization: Bearer abc123
Accept: application/json
```

In this example:
- `GET` means read data
- `/users/42` means user with id 42
- `include=orders` asks for extra related data
- `Authorization` carries the login token

---

## 4. Resources and endpoints

A **resource** is a thing your API manages.
Examples:
- users
- orders
- products
- posts
- comments

An **endpoint** is the URL used to access a resource.

Examples:
- `/users`
- `/users/42`
- `/orders`
- `/products/10`

### Resource thinking
A good API usually models real things as nouns.
Use nouns, not verbs, in the URL.

Good:
- `/users`
- `/orders`
- `/invoices`

Less good:
- `/getUsers`
- `/createOrder`
- `/deleteInvoice`

Why? Because the HTTP method already tells the action.
The URL should describe the thing.

---

## 5. HTTP methods

HTTP methods tell the API what action to perform.

### GET
Use GET to read data.
It should not change data.

Example:

```http
GET /users
```

This means: give me the list of users.

### POST
Use POST to create something new.

Example:

```http
POST /users
Content-Type: application/json

{
  "name": "Asha",
  "email": "asha@example.com"
}
```

This means: create a new user.

### PUT
Use PUT to replace a resource completely.
If the resource exists, update all of it.
If the design allows, it may create the resource at a known URL.

Example:

```http
PUT /users/42
Content-Type: application/json

{
  "name": "Asha Verma",
  "email": "asha@example.com"
}
```

### PATCH
Use PATCH to change only part of a resource.

Example:

```http
PATCH /users/42
Content-Type: application/json

{
  "name": "Asha Verma"
}
```

### DELETE
Use DELETE to remove a resource.

Example:

```http
DELETE /users/42
```

---

## 6. What makes a good endpoint?

A good endpoint is:
- easy to understand
- consistent with other endpoints
- based on a resource
- stable over time

### Good example
- `GET /users`
- `GET /users/42`
- `POST /users`
- `PATCH /users/42`
- `DELETE /users/42`

### Why this is good
The path tells you the resource.
The HTTP method tells you the action.
That separation keeps the API simple.

---

## 7. Request and response

The client sends a request.
The server sends a response.

A response usually contains:
- status code
- headers
- body

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": 42,
  "name": "Asha Verma",
  "email": "asha@example.com"
}
```

### What the parts mean
- `200 OK` means the request worked
- `Content-Type: application/json` says the body is JSON
- the body contains the actual data

---

## 8. Status codes

Status codes tell the client what happened.

### 200 OK
The request worked.
Usually used for successful GET, PUT, PATCH, or DELETE responses.

### 201 Created
A new resource was created.
Usually used after POST.

Example:

```http
HTTP/1.1 201 Created
Location: /users/42
```

### 204 No Content
The request worked, but there is no body to return.
Often used after DELETE.

### 400 Bad Request
The client sent invalid data.
Example: missing required fields.

### 401 Unauthorized
The client is not authenticated.
This usually means the login token is missing or invalid.

### 403 Forbidden
The client is authenticated but not allowed to do the action.

### 404 Not Found
The resource does not exist.

### 409 Conflict
The request conflicts with existing data.
Example: trying to create a user with an email that already exists.

### 500 Internal Server Error
Something went wrong on the server.
This is usually a bug or unexpected failure.

---

## 9. JSON data

Most APIs use JSON because it is simple and readable.

Example JSON:

```json
{
  "id": 42,
  "name": "Asha",
  "active": true,
  "tags": ["admin", "team-lead"]
}
```

### JSON basics
- strings use double quotes
- numbers do not use quotes
- booleans are `true` or `false`
- arrays use square brackets
- objects use curly braces

JSON should be easy to read and predictable.

---

## 10. Designing good data shapes

A data shape is the structure of the response body.

A good data shape:
- is consistent across endpoints
- uses clear field names
- does not repeat unnecessary data
- is easy for the client to parse

### Example of a user object

```json
{
  "id": 42,
  "name": "Asha Verma",
  "email": "asha@example.com",
  "createdAt": "2026-04-17T10:00:00Z"
}
```

### Why these field names are good
- `id` is short and clear
- `createdAt` is a standard timestamp style
- `email` is obvious
- `name` is simple and direct

### Avoid confusion
Use one naming style consistently.
For example, choose one of these and keep using it:
- `createdAt`
- `created_at`

Do not mix styles inside the same API unless there is a strong reason.

---

## 11. Naming rules

Names matter a lot in API design.

### Use clear nouns
Good:
- `users`
- `orders`
- `products`

Avoid vague names like:
- `data`
- `stuff`
- `items1`

### Use plural for collections
Many APIs use plural nouns for collections:
- `/users`
- `/orders`
- `/products`

Then use a specific id for a single item:
- `/users/42`
- `/orders/9001`

This is not a strict law, but it is a common and easy pattern.

---

## 12. Creating, reading, updating, deleting

Most beginner APIs follow CRUD.
CRUD stands for:
- **Create**
- **Read**
- **Update**
- **Delete**

### Example with users
- Create: `POST /users`
- Read all: `GET /users`
- Read one: `GET /users/42`
- Update: `PATCH /users/42`
- Delete: `DELETE /users/42`

CRUD is not the whole story, but it is a very common starting point.

---

## 13. Query parameters

Query parameters are extra values added to the URL.
They are useful for filtering, sorting, and pagination.

Example:

```http
GET /users?role=admin&sort=name&page=2
```

Here:
- `role=admin` filters the data
- `sort=name` sorts by name
- `page=2` asks for the second page

### When to use query parameters
Use them for optional request settings.
Do not use them for the main identity of a resource.

---

## 14. Filtering, sorting, and pagination

These three ideas are important when a resource can have many records.

### Filtering
Filtering means showing only data that matches a condition.

Example:

```http
GET /users?role=admin
```

This means: only users with role admin.

### Sorting
Sorting means arranging data in order.

Example:

```http
GET /users?sort=name
```

This means: order users by name.

### Pagination
Pagination means splitting large results into smaller pages.
This keeps responses faster and easier to manage.

Example:

```http
GET /users?page=1&limit=20
```

This means: send 20 users per page, starting with page 1.

### Why pagination matters
Without pagination, a big database could return too much data at once.
That can slow down the server, the network, and the client.

---

## 15. Request body

The request body contains data sent to the server.
It is usually used with POST, PUT, or PATCH.

Example:

```http
POST /products
Content-Type: application/json

{
  "name": "Keyboard",
  "price": 49.99,
  "stock": 20
}
```

### What to put in the body
Put the information needed to create or update the resource.
Do not put extra meaningless data.

---

## 16. Validation

Validation means checking whether the data is correct before saving it.

Example checks:
- name should not be empty
- email should look like an email
- price should not be negative
- required fields must be present

### Why validation matters
Validation protects your system from bad data.
It also helps users understand what they did wrong.

### Example validation response

```json
{
  "error": {
    "message": "Validation failed",
    "fields": {
      "email": "Email is required",
      "price": "Price must be greater than 0"
    }
  }
}
```

This is helpful because the client can show precise messages.

---

## 17. Error design

Good error design is very important.
An error response should be:
- clear
- consistent
- useful
- machine-readable

### Example error format

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User with id 42 was not found",
    "details": []
  }
}
```

### Why this is good
- `code` helps the client understand the type of problem
- `message` is human-readable
- `details` can contain extra information

### A useful rule
Do not return only a vague message like `Something went wrong` if you can give more helpful feedback.

---

## 18. Authentication and authorization

These words are easy to mix up, but they mean different things.

### Authentication
Authentication answers: **Who are you?**

Example:
- logging in with email and password
- sending a token in the `Authorization` header

### Authorization
Authorization answers: **What are you allowed to do?**

Example:
- a normal user can read their own profile
- an admin can delete users

### Common token header

```http
Authorization: Bearer abc123
```

This means the client is sending a bearer token.
The server checks whether the token is valid.

---

## 19. Idempotency

Idempotency is a fancy word, but the idea is simple.
It means doing the same request many times gives the same result as doing it once.

### Usually idempotent methods
- GET
- PUT
- DELETE

### Usually not idempotent
- POST

Example:
- `DELETE /users/42` called once or many times should not create new data
- `POST /users` usually creates a new user each time, so it is not idempotent

### Why this matters
Idempotency helps with retries.
If a network fails, the client may send the request again.
A safe design reduces accidental duplicate actions.

---

## 20. Versioning

Versioning means keeping track of API versions.
This helps when you need to change the API without breaking old clients.

### Common version styles
- URL versioning: `/v1/users`
- header versioning: using a version in headers

### Simple example

```http
GET /v1/users
```

### Why versioning matters
If you change the structure of responses or remove fields, old clients may stop working.
A version lets you support old and new behavior at the same time.

---

## 21. Backward compatibility

Backward compatibility means new changes should still work with old clients whenever possible.

### Good compatibility habits
- add new fields instead of renaming old ones
- keep old fields for a while before removing them
- do not change meaning without warning
- introduce new endpoints when needed

### Example
If `name` already exists, do not suddenly rename it to `fullName` without a migration plan.
Instead, you might add `fullName` first and keep `name` until clients move over.

---

## 22. Rate limiting

Rate limiting controls how many requests a client can make in a period of time.

### Why rate limiting exists
- it protects the server from abuse
- it reduces accidental overload
- it keeps the API fair for many users

### Example response

```http
HTTP/1.1 429 Too Many Requests
```

This means the client must slow down.

---

## 23. Caching

Caching means storing a response for a short time so it can be reused.

### Why caching helps
- faster responses
- less server load
- better user experience

### Good caching candidates
- public read-only data
- data that does not change every second

### Simple idea
If the same request is sent many times, the server or browser may reuse the saved response instead of generating it again.

---

## 24. Consistency rules

Consistency means doing things the same way across the API.

### Keep these consistent
- naming style
- response format
- error format
- status code usage
- date format
- plural vs singular resource naming

### Why consistency matters
When the API behaves predictably, developers learn it faster and make fewer mistakes.

---

## 25. A small example API

Here is a tiny example for a book API.

### List books

```http
GET /books
```

Response:

```json
{
  "data": [
    {
      "id": 1,
      "title": "Clean Code",
      "author": "Robert C. Martin"
    },
    {
      "id": 2,
      "title": "Designing APIs",
      "author": "Jane Doe"
    }
  ]
}
```

### Create a book

```http
POST /books
Content-Type: application/json

{
  "title": "The Pragmatic Programmer",
  "author": "Andrew Hunt"
}
```

Response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "data": {
    "id": 3,
    "title": "The Pragmatic Programmer",
    "author": "Andrew Hunt"
  }
}
```

### Update a book

```http
PATCH /books/3
Content-Type: application/json

{
  "title": "The Pragmatic Programmer 2nd Edition"
}
```

### Delete a book

```http
DELETE /books/3
```

---

## 26. Example in JavaScript using fetch

This example shows how a client might call an API.

```javascript
async function getUsers() {
  const response = await fetch('https://api.example.com/users');

  if (!response.ok) {
    throw new Error('Request failed');
  }

  const data = await response.json();
  console.log(data);
}
```

### What this code means
- `fetch` sends the request
- `response.ok` checks whether the server returned a success code
- `response.json()` reads the JSON response
- `console.log(data)` prints the result

---

## 27. Example in cURL

cURL is a command-line tool for sending HTTP requests.

### GET request

```bash
curl https://api.example.com/users
```

### POST request

```bash
curl -X POST https://api.example.com/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Asha","email":"asha@example.com"}'
```

### Why cURL is useful
It helps you test APIs quickly without writing a full app.

---

## 28. OpenAPI and documentation

An API should be documented.
Documentation tells people:
- what endpoints exist
- what each endpoint does
- what data to send
- what response to expect
- what errors may happen

### OpenAPI
OpenAPI is a standard way to describe REST APIs.
It can be used to generate docs, clients, and test tools.

### Why docs matter
Even a good API becomes hard to use if nobody understands it.
Documentation is part of API design, not an extra bonus.

---

## 29. Design checklist

Before finalizing an API, ask:
- Is the naming clear?
- Are the endpoints resource-based?
- Are HTTP methods used correctly?
- Are responses consistent?
- Are errors helpful?
- Is validation strict enough?
- Does pagination exist for large lists?
- Is versioning planned?
- Will the API still make sense in six months?

---

## 30. Common mistakes

### Mistake 1: putting verbs in URLs
Bad:
- `/getUsers`
- `/createUser`

Better:
- `GET /users`
- `POST /users`

### Mistake 2: inconsistent response formats
Bad:
- one endpoint returns `{ user: ... }`
- another returns `{ data: ... }`
- another returns raw arrays

Better:
- use one style everywhere

### Mistake 3: weak error messages
Bad:
- `Error`
- `Invalid request`

Better:
- explain what field failed and why

### Mistake 4: no validation
If you skip validation, bad data can enter your system.

### Mistake 5: no version strategy
Without versioning, changes can break existing apps.

---

## 31. Simple mental model

When designing an API, remember this order:

1. What real thing am I exposing?
2. What should the resource name be?
3. What actions are needed?
4. Which HTTP methods match those actions?
5. What request data is required?
6. What response should come back?
7. What can go wrong?
8. How will I keep it consistent over time?

If you answer these questions clearly, your API design will usually be much better.

---

## 32. Final summary

API design is about making software talk in a clear and reliable way.
A good API:
- uses simple resource names
- uses HTTP methods correctly
- returns consistent JSON
- handles errors clearly
- validates input
- stays compatible over time
- is easy for developers to learn

If you keep the design simple, predictable, and well documented, people will be able to use it faster and with fewer mistakes.

---

## 33. Short practice ideas

Try designing APIs for these:
- a todo app
- a library system
- an online store
- a school student portal

For each one, write:
- the resources
- the endpoints
- the HTTP methods
- one example request
- one example response
- one error response

That practice will help the ideas become natural.
