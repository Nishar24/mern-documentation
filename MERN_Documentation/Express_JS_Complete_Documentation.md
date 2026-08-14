# Express.js — Complete Documentation

> **Format:** Hinglish Explanation → Syntax → Example → Code Explanation → Important Points → Interview Questions

---

# 01 — Introduction to Express.js

## Explanation

**Express.js** Node.js ka ek **web framework** hai jo server-side applications aur APIs banana easy banata hai.

Node.js se hum server bana sakte hain, lekin Express.js us server ke andar:

* Routes banana
* API banana
* Request handle karna
* Response bhejna
* Middleware use karna
* Error handling
* Authentication
* REST APIs

jaise kaam ko simple bana deta hai.

### Simple Flow

```text
Client
   ↓
Request
   ↓
Express.js
   ↓
Route
   ↓
Controller / Logic
   ↓
Database
   ↓
Response
   ↓
Client
```

---

# 02 — Express.js Install Karna

Sabse pehle Node.js installed hona chahiye.

Project folder banao:

```bash
mkdir express-app
cd express-app
```

NPM project initialize karo:

```bash
npm init -y
```

Express install karo:

```bash
npm install express
```

---

# 03 — First Express Server

## Code

```javascript
const express = require("express");

const app = express();

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## Explanation

### `require("express")`

```javascript
const express = require("express");
```

Express package ko project me import karta hai.

### `express()`

```javascript
const app = express();
```

Express application create karta hai.

`app` ke through hum:

* routes
* middleware
* server configuration

handle karenge.

### `app.listen()`

```javascript
app.listen(3000);
```

Server ko port `3000` par start karta hai.

Browser me:

```text
http://localhost:3000
```

open kar sakte hain.

---

# 04 — GET Route

Client jab kisi URL par GET request bhejta hai, usko handle karne ke liye `app.get()` use karte hain.

## Syntax

```javascript
app.get("/route", (req, res) => {
    // response
});
```

## Example

```javascript
app.get("/", (req, res) => {
    res.send("Hello Express");
});
```

Ab:

```text
http://localhost:3000/
```

open karne par:

```text
Hello Express
```

show hoga.

---

# 05 — Complete First Express Application

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello Express");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## Code Explanation

```javascript
const express = require("express");
```

Express import kiya.

```javascript
const app = express();
```

Express application create ki.

```javascript
app.get("/", ...)
```

Home route create kiya.

```javascript
res.send("Hello Express");
```

Client ko response bheja.

```javascript
app.listen(3000);
```

Server ko port `3000` par start kiya.

---

# 06 — Request and Response

Express route me commonly do important objects milte hain:

```javascript
req
res
```

### `req`

`req` = **Request**

Client se server ko jo information aa rahi hai usko access karne ke liye.

### `res`

`res` = **Response**

Server se client ko response bhejne ke liye.

---

## Example

```javascript
app.get("/about", (req, res) => {

    console.log(req);

    res.send("About Page");

});
```

---

# 07 — res.send()

Client ko response bhejne ke liye `res.send()` use kar sakte hain.

```javascript
app.get("/", (req, res) => {

    res.send("Welcome to my website");

});
```

---

# 08 — res.json()

API me JSON response bhejne ke liye `res.json()` commonly use hota hai.

```javascript
app.get("/user", (req, res) => {

    res.json({
        name: "Nishar",
        age: 26,
        role: "Developer"
    });

});
```

Response:

```json
{
    "name": "Nishar",
    "age": 26,
    "role": "Developer"
}
```

---

# 09 — HTTP Methods

REST API me commonly ye HTTP methods use hote hain:

```text
GET
POST
PUT
PATCH
DELETE
```

| Method | Purpose                         |
| ------ | ------------------------------- |
| GET    | Data read karna                 |
| POST   | New data create karna           |
| PUT    | Existing data update karna      |
| PATCH  | Existing data ka partial update |
| DELETE | Data delete karna               |

---

# 10 — POST Request

New data create karne ke liye POST request use hoti hai.

```javascript
app.post("/users", (req, res) => {

    res.send("User created");

});
```

---

# 11 — Express JSON Middleware

POST/PUT/PATCH request me JSON data receive karne ke liye:

```javascript
app.use(express.json());
```

use karte hain.

## Example

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {

    console.log(req.body);

    res.json({
        message: "User created",
        data: req.body
    });

});

app.listen(3000);
```

Agar client ye JSON bhejta hai:

```json
{
    "name": "Nishar",
    "age": 26
}
```

to:

```javascript
req.body
```

me ye data milega.

---

# 12 — req.body

Request body se data access karne ke liye:

```javascript
req.body
```

Example:

```javascript
app.post("/users", (req, res) => {

    const name = req.body.name;
    const age = req.body.age;

    res.json({
        name: name,
        age: age
    });

});
```

---

# 13 — Route Parameters

URL ke andar dynamic value receive karne ke liye route parameters use hote hain.

## Example

```javascript
app.get("/users/:id", (req, res) => {

    console.log(req.params.id);

    res.send(`User ID: ${req.params.id}`);

});
```

Agar URL:

```text
/users/101
```

hai to:

```javascript
req.params.id
```

ki value:

```text
101
```

hogi.

---

# 14 — Multiple Route Parameters

```javascript
app.get("/users/:userId/posts/:postId", (req, res) => {

    res.json({
        userId: req.params.userId,
        postId: req.params.postId
    });

});
```

URL:

```text
/users/10/posts/50
```

Response:

```json
{
    "userId": "10",
    "postId": "50"
}
```

---

# 15 — Query Parameters

URL ke end me `?` ke baad jo parameters bhejte hain unhe **query parameters** kehte hain.

Example:

```text
/users?name=Nishar&age=26
```

Express me:

```javascript
req.query
```

se access karte hain.

## Example

```javascript
app.get("/users", (req, res) => {

    console.log(req.query);

    res.json(req.query);

});
```

URL:

```text
/users?name=Nishar&age=26
```

Response:

```json
{
    "name": "Nishar",
    "age": "26"
}
```

---

# 16 — Route Params vs Query Params

### Route Parameter

```text
/users/101
```

Access:

```javascript
req.params.id
```

### Query Parameter

```text
/users?id=101
```

Access:

```javascript
req.query.id
```

### Difference

| Route Params     | Query Params    |
| ---------------- | --------------- |
| URL path ka part | URL ke end me   |
| `/users/101`     | `/users?id=101` |
| `req.params`     | `req.query`     |

---

# 17 — PUT Request

Complete existing resource ko update karne ke liye `PUT` use hota hai.

```javascript
app.put("/users/:id", (req, res) => {

    res.json({
        message: "User updated",
        id: req.params.id
    });

});
```

---

# 18 — PATCH Request

Existing resource ke **specific/partial fields** update karne ke liye `PATCH` use hota hai.

```javascript
app.patch("/users/:id", (req, res) => {

    res.json({
        message: "User partially updated",
        id: req.params.id
    });

});
```

---

# 19 — DELETE Request

Data delete karne ke liye `DELETE` method use hota hai.

```javascript
app.delete("/users/:id", (req, res) => {

    res.json({
        message: "User deleted",
        id: req.params.id
    });

});
```

---

# 20 — Middleware

## Explanation

**Middleware** ek function hota hai jo request aur response ke beech execute hota hai.

Flow:

```text
Request
   ↓
Middleware
   ↓
Route
   ↓
Response
```

Middleware ka use:

* Authentication
* Logging
* Validation
* JSON parsing
* Error handling
* Authorization

etc. ke liye hota hai.

---

# 21 — Basic Middleware

```javascript
app.use((req, res, next) => {

    console.log("Middleware executed");

    next();

});
```

### `next()`

`next()` Express ko batata hai:

> Ab next middleware ya route par jao.

Agar middleware me `next()` nahi call kiya aur response bhi nahi bheja, request hang ho sakti hai.

---

# 22 — Logger Middleware

```javascript
app.use((req, res, next) => {

    console.log(
        req.method,
        req.url
    );

    next();

});
```

Agar user:

```text
GET /users
```

request karega to console me method aur URL print hoga.

---

# 23 — Built-in Middleware

Express ke kuch built-in middleware:

```javascript
express.json()
```

JSON request body parse karne ke liye.

```javascript
express.urlencoded({
    extended: true
})
```

URL-encoded form data parse karne ke liye.

---

# 24 — express.urlencoded()

HTML forms se URL-encoded data receive karne ke liye:

```javascript
app.use(
    express.urlencoded({
        extended: true
    })
);
```

---

# 25 — Router

Large application me saare routes `app.js` me rakhna messy ho sakta hai.

Isliye Express ka `Router` use karte hain.

## users.routes.js

```javascript
const express = require("express");

const router = express.Router();

router.get("/", (req, res) => {
    res.send("All Users");
});

router.get("/:id", (req, res) => {
    res.send(`User ${req.params.id}`);
});

module.exports = router;
```

---

# 26 — Router ko Main App me Use Karna

### app.js

```javascript
const express = require("express");

const app = express();

const userRoutes =
    require("./routes/users.routes");

app.use("/users", userRoutes);

app.listen(3000);
```

Ab:

```text
GET /users
```

aur:

```text
GET /users/101
```

work karenge.

---

# 27 — Static Files

Images, CSS, JavaScript aur other static files serve karne ke liye:

```javascript
app.use(
    express.static("public")
);
```

Agar structure:

```text
project
│
├── app.js
│
└── public
    ├── index.html
    ├── style.css
    └── image.png
```

hai, to Express `public` folder ki files serve kar sakta hai.

---

# 28 — Status Codes

HTTP response ke saath status code bhi bhej sakte hain.

```javascript
res.status(200).json({
    message: "Success"
});
```

Common status codes:

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

# 29 — 201 Created

New resource create hone par:

```javascript
res.status(201).json({
    message: "User created"
});
```

`201` ka meaning hai **Created**.

---

# 30 — 404 Not Found

Agar requested route/resource available nahi hai:

```javascript
app.use((req, res) => {

    res.status(404).json({
        message: "Route not found"
    });

});
```

Is middleware ko generally routes ke baad rakha jata hai.

---

# 31 — Error Handling

Express application me errors handle karne ke liye error-handling middleware use kar sakte hain.

## Syntax

```javascript
app.use((err, req, res, next) => {

    // error handling

});
```

Notice karo isme **4 parameters** hain:

```text
err
req
res
next
```

---

## Example

```javascript
app.use((err, req, res, next) => {

    console.error(err);

    res.status(500).json({
        message: "Something went wrong"
    });

});
```

---

# 32 — next(error)

Error ko error-handling middleware tak bhejne ke liye:

```javascript
next(error);
```

Example:

```javascript
app.get("/users", (req, res, next) => {

    try {

        throw new Error("Database error");

    } catch (error) {

        next(error);

    }

});
```

---

# 33 — REST API

## Explanation

**REST API** ek architectural style hai jisme resources ko HTTP methods aur URLs ke through access/manage kiya jata hai.

Example:

```text
GET     /users
GET     /users/10
POST    /users
PUT     /users/10
PATCH   /users/10
DELETE  /users/10
```

Ye ek typical REST-style API structure hai.

---

# 34 — CRUD

CRUD ka meaning:

```text
C → Create
R → Read
U → Update
D → Delete
```

REST API me:

| CRUD   | HTTP Method |
| ------ | ----------- |
| Create | POST        |
| Read   | GET         |
| Update | PUT/PATCH   |
| Delete | DELETE      |

---

# 35 — Controller

Large applications me route ke andar saara business logic likhna avoid karte hain.

Example structure:

```text
project
│
├── controllers
│   └── userController.js
│
├── routes
│   └── userRoutes.js
│
├── models
│   └── userModel.js
│
├── middleware
│   └── authMiddleware.js
│
└── app.js
```

Controller me business logic rakh sakte hain.

---

## Controller Example

```javascript
const getUsers = (req, res) => {

    res.json({
        message: "All users"
    });

};

module.exports = {
    getUsers
};
```

---

# 36 — Controller ko Route se Connect Karna

```javascript
const express = require("express");

const router = express.Router();

const {
    getUsers
} = require("../controllers/userController");

router.get("/", getUsers);

module.exports = router;
```

Isse routes aur business logic separate rehte hain.

---

# 37 — Environment Variables

Sensitive/configuration values ko directly code me hard-code nahi karna chahiye.

Example:

```text
PORT
MONGO_URI
JWT_SECRET
```

ke liye `.env` file use kar sakte hain.

Install:

```bash
npm install dotenv
```

`.env`:

```env
PORT=3000
```

JavaScript:

```javascript
require("dotenv").config();

const port =
    process.env.PORT || 5000;

app.listen(port, () => {
    console.log(
        `Server running on ${port}`
    );
});
```

---

# 38 — CORS

Agar frontend aur backend different origins par chal rahe hain, to browser CORS restrictions apply kar sakta hai.

CORS middleware install:

```bash
npm install cors
```

Use:

```javascript
const cors = require("cors");

app.use(cors());
```

Example:

```text
React
localhost:5173
      ↓
Express API
localhost:3000
```

Different ports ki wajah se CORS configuration relevant ho sakti hai.

---

# 39 — Express + MongoDB

Express khud database nahi hai.

Database ke saath connect karne ke liye commonly MongoDB + Mongoose use kiya jata hai.

Typical MERN architecture:

```text
React
   ↓
Express.js
   ↓
Node.js
   ↓
MongoDB
```

Mongoose install:

```bash
npm install mongoose
```

---

# 40 — Express Application ka Typical Structure

```text
backend/
│
├── controllers/
│   └── userController.js
│
├── models/
│   └── userModel.js
│
├── routes/
│   └── userRoutes.js
│
├── middleware/
│   └── authMiddleware.js
│
├── config/
│   └── db.js
│
├── .env
├── app.js
├── package.json
└── server.js
```

---

# 41 — Express.js ka MERN me Role

MERN ka full form:

```text
M → MongoDB
E → Express.js
R → React.js
N → Node.js
```

Flow:

```text
React Frontend
      ↓
HTTP Request
      ↓
Express Route
      ↓
Controller
      ↓
MongoDB
      ↓
Controller
      ↓
JSON Response
      ↓
React
```

---

# 42 — Express.js Important Concepts Revision

```text
Express
│
├── Server
├── Routes
├── Request
├── Response
├── Middleware
├── Router
├── Route Parameters
├── Query Parameters
├── Request Body
├── HTTP Methods
├── Status Codes
├── Error Handling
├── REST API
├── CRUD
├── Controllers
├── CORS
├── Environment Variables
└── Database Integration
```

---

# 43 — Common Mistakes

### 1. `express.json()` bhool jana

Agar JSON body receive karni hai:

```javascript
app.use(express.json());
```

zaroor lagao.

### 2. `next()` bhool jana

Middleware request ko next stage par forward nahi karega.

### 3. Wrong route

```javascript
app.get("/user", ...)
```

aur request:

```text
/users
```

bhej di → route match nahi hoga.

### 4. `req.params` aur `req.query` confuse karna

```text
/users/10
→ req.params

/users?id=10
→ req.query
```

### 5. Sensitive data code me hard-code karna

MongoDB URI, JWT secret etc. ke liye `.env` use karo.

---

# 44 — Interview Questions

### Q1. Express.js kya hai?

**Answer:**
Express.js Node.js ka lightweight web framework hai jo server, routing, middleware aur REST APIs develop karna easy banata hai.

### Q2. Node.js aur Express.js me kya difference hai?

**Answer:**

```text
Node.js
→ JavaScript runtime environment

Express.js
→ Node.js ke upar bana web framework
```

### Q3. Middleware kya hota hai?

**Answer:**
Middleware ek function hota hai jo request aur response ke beech execute hota hai aur request processing, authentication, logging, validation etc. handle kar sakta hai.

### Q4. `req.params` kya hai?

**Answer:**
URL ke dynamic route parameters ko access karne ke liye use hota hai.

```javascript
/users/:id
```

### Q5. `req.query` kya hai?

**Answer:**
URL ke query parameters ko access karne ke liye use hota hai.

```text
/users?id=10
```

### Q6. `req.body` kya hai?

**Answer:**
Client se request body me bheje gaye data ko access karne ke liye use hota hai.

### Q7. `res.send()` aur `res.json()` me difference?

**Answer:**
`res.send()` general response bhejne ke liye use hota hai, jabki `res.json()` specifically JSON response bhejne ke liye commonly use hota hai.

### Q8. `app.use()` kya karta hai?

**Answer:**
Middleware ya router ko application ke saath register karne ke liye use hota hai.

### Q9. Express Router kya hai?

**Answer:**
Express Router routes ko separate modules/files me organize karne ke liye use hota hai.

### Q10. REST API kya hai?

**Answer:**
REST API resources ko HTTP methods aur URLs ke through access/manage karne ka standard architectural approach hai.

### Q11. CRUD kya hai?

**Answer:**

```text
Create → POST
Read   → GET
Update → PUT/PATCH
Delete → DELETE
```

### Q12. CORS kya hai?

**Answer:**
CORS browser security mechanism hai jo different origins ke beech requests ko control karta hai.

### Q13. Express me JSON body kaise parse karte hain?

```javascript
app.use(express.json());
```

### Q14. Error-handling middleware ko kaise identify karte hain?

**Answer:**
Usme 4 parameters hote hain:

```javascript
(err, req, res, next)
```

---

# 45 — Practice Project

Express seekhne ke baad ek simple **User REST API** banao.

### Requirements

```text
GET     /users
GET     /users/:id
POST    /users
PUT     /users/:id
PATCH   /users/:id
DELETE  /users/:id
```

### User Object

```javascript
{
    id: 1,
    name: "Nishar",
    email: "nishar@example.com",
    age: 26
}
```

### Practice me ye concepts use karo:

* Express server
* Routes
* `GET`
* `POST`
* `PUT`
* `PATCH`
* `DELETE`
* `req.body`
* `req.params`
* `req.query`
* `res.json()`
* Status codes
* Middleware
* Router
* Controller
* Error handling
* `.env`
* CORS

---

# 46 — Express.js Quick Revision

```text
Express.js
    ↓
Node.js Web Framework

app.listen()
    ↓
Server start

app.get()
    ↓
GET route

app.post()
    ↓
POST route

app.put()
    ↓
PUT route

app.patch()
    ↓
PATCH route

app.delete()
    ↓
DELETE route

req.params
    ↓
URL parameters

req.query
    ↓
Query parameters

req.body
    ↓
Request body

res.send()
    ↓
Response

res.json()
    ↓
JSON response

app.use()
    ↓
Middleware / Router

express.Router()
    ↓
Routes organize karna

next()
    ↓
Next middleware/handler

CRUD
    ↓
Create Read Update Delete
```

---

## ⭐ Express.js Interview ke liye sabse important topics

```text
1. Node.js vs Express.js
2. Express Server
3. Routing
4. HTTP Methods
5. req / res
6. req.body
7. req.params
8. req.query
9. Middleware
10. next()
11. Router
12. REST API
13. CRUD
14. Status Codes
15. Error Handling
16. Controllers
17. CORS
18. dotenv
19. MongoDB/Mongoose integration
20. Express + React communication
```

**Ye Express.js ka proper documentation hai jisme sirf code nahi, concepts + Hinglish explanation + examples + interview preparation bhi included hai.**
