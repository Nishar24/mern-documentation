# Node.js — Complete Documentation

> **Format:** Hinglish Explanation → Syntax → Example → Code Explanation → Important Points → Interview Questions

---

# 01 — Introduction to Node.js

## Explanation

**Node.js** ek **JavaScript runtime environment** hai jo JavaScript ko browser ke bahar run karne deta hai.

Normally JavaScript browser me run hoti hai:

```text
JavaScript
    ↓
Browser
    ↓
Web Page
```

Node.js ke through:

```text
JavaScript
    ↓
Node.js
    ↓
Server / Backend
```

Isliye Node.js ka use mainly **backend development** me hota hai.

---

## Node.js ka Use

Node.js se hum:

* Web Servers bana sakte hain
* REST APIs bana sakte hain
* Backend applications bana sakte hain
* Database ke saath kaam kar sakte hain
* Authentication implement kar sakte hain
* File system access kar sakte hain
* Real-time applications bana sakte hain
* CLI tools bana sakte hain

---

# 02 — Node.js vs JavaScript

| JavaScript                       | Node.js                           |
| -------------------------------- | --------------------------------- |
| Programming language             | Runtime environment               |
| Browser me commonly run hoti hai | Browser ke bahar JS run karta hai |
| DOM access kar sakti hai         | Direct DOM nahi hota              |
| Frontend me use                  | Backend me commonly use           |
| Browser APIs available           | Node APIs available               |

### Important

**Node.js koi programming language nahi hai.**

JavaScript language hai aur Node.js JavaScript ko browser ke bahar execute karne ka environment hai.

---

# 03 — Node.js Install Check Karna

Terminal/CMD me:

```bash
node -v
```

Example:

```text
v22.x.x
```

NPM check:

```bash
npm -v
```

---

# 04 — First Node.js Program

Ek file banao:

```text
app.js
```

Code:

```javascript
console.log("Hello Node.js");
```

Run:

```bash
node app.js
```

Output:

```text
Hello Node.js
```

### Explanation

Browser ke console ki zarurat nahi hai.

Node.js directly JavaScript file execute kar raha hai.

---

# 05 — Node.js Runtime

Node.js JavaScript code ko execute karne ke liye **V8 JavaScript engine** use karta hai.

V8 originally Chromium/Chrome ecosystem ka JavaScript engine hai.

Simple flow:

```text
JavaScript Code
      ↓
Node.js
      ↓
V8 Engine
      ↓
Machine Code / Execution
```

---

# 06 — Node.js Architecture

Node.js ka important concept hai:

```text
Single Thread
+
Event Loop
+
Non-blocking I/O
```

Is architecture ki wajah se Node.js I/O-heavy applications ke liye useful hai.

---

# 07 — Synchronous vs Asynchronous

## Synchronous

Synchronous code ek kaam complete hone ke baad next kaam karta hai.

```javascript
console.log("Start");

console.log("Task");

console.log("End");
```

Output:

```text
Start
Task
End
```

---

## Asynchronous

Asynchronous operation ke complete hone ka wait kiye bina program doosra kaam continue kar sakta hai.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Task");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Task
```

### Explanation

`setTimeout()` ka task baad me execute hua.

---

# 08 — Event Loop

## Explanation

Node.js ka **Event Loop** asynchronous operations ko efficiently handle karne me important role play karta hai.

Simple concept:

```text
JavaScript Code
      ↓
Call Stack
      ↓
Async Operation
      ↓
Callback / Promise
      ↓
Event Loop
      ↓
Call Stack
```

Isliye Node.js multiple I/O operations ko efficiently handle kar sakta hai.

---

# 09 — Blocking vs Non-Blocking

## Blocking

Agar ek operation complete hone tak next code wait kare:

```text
Task 1
  ↓
Wait
  ↓
Task 2
  ↓
Task 3
```

Ye blocking behavior hai.

---

## Non-Blocking

```text
Task 1
  ↓
Async operation
  ↓
Task 2
  ↓
Task 3
```

Async operation background mechanisms ke through handle hota hai aur main JavaScript execution unnecessarily block nahi hoti.

---

# 10 — Node.js Modules

Node.js me code ko reusable files/modules me divide kar sakte hain.

Example:

```text
project
│
├── app.js
└── math.js
```

---

# 11 — CommonJS Module

### math.js

```javascript
const add = (a, b) => {
    return a + b;
};

module.exports = add;
```

### app.js

```javascript
const add = require("./math");

console.log(add(10, 20));
```

Output:

```text
30
```

---

## Explanation

```javascript
module.exports
```

kisi value/function ko doosri file me export karta hai.

```javascript
require()
```

exported module ko import karta hai.

---

# 12 — Multiple Values Export Karna

### math.js

```javascript
const add = (a, b) => a + b;

const subtract = (a, b) => a - b;

module.exports = {
    add,
    subtract
};
```

### app.js

```javascript
const {
    add,
    subtract
} = require("./math");

console.log(add(10, 5));

console.log(subtract(10, 5));
```

Output:

```text
15
5
```

---

# 13 — ES Modules

Modern Node.js projects me ES Modules bhi use kar sakte hain.

### math.js

```javascript
export const add = (a, b) => {
    return a + b;
};
```

### app.js

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

Project configuration me ES modules enable karne ke liye `package.json` me:

```json
{
    "type": "module"
}
```

use kar sakte hain.

---

# 14 — Built-in Modules

Node.js kuch modules already provide karta hai.

Important modules:

```text
fs
path
http
os
url
events
crypto
```

Inhe generally separately install nahi karna padta.

---

# 15 — File System Module

`fs` module files ke saath kaam karne ke liye use hota hai.

```javascript
const fs = require("fs");
```

---

# 16 — File Read Karna

### Example

```javascript
const fs = require("fs");

fs.readFile(
    "data.txt",
    "utf8",
    (err, data) => {

        if (err) {
            console.log(err);
            return;
        }

        console.log(data);

    }
);
```

### Explanation

```text
readFile()
↓
File read karta hai
↓
Callback execute hota hai
```

`err` me error aa sakta hai aur `data` me file ka content.

---

# 17 — File Write Karna

```javascript
const fs = require("fs");

fs.writeFile(
    "data.txt",
    "Hello Node.js",
    (err) => {

        if (err) {
            console.log(err);
            return;
        }

        console.log("File created");

    }
);
```

Agar file exist nahi karti to create ho sakti hai.

Agar exist karti hai to content overwrite ho sakta hai.

---

# 18 — File Append Karna

Existing file ke end me data add karne ke liye:

```javascript
const fs = require("fs");

fs.appendFile(
    "data.txt",
    "\nNew data",
    (err) => {

        if (err) {
            console.log(err);
        }

    }
);
```

---

# 19 — File Delete Karna

```javascript
const fs = require("fs");

fs.unlink(
    "data.txt",
    (err) => {

        if (err) {
            console.log(err);
            return;
        }

        console.log("File deleted");

    }
);
```

---

# 20 — `fs/promises`

Modern asynchronous code me Promise-based API use kar sakte hain.

```javascript
const fs = require("fs/promises");
```

Example:

```javascript
const fs = require("fs/promises");

async function readData() {

    try {

        const data =
            await fs.readFile(
                "data.txt",
                "utf8"
            );

        console.log(data);

    } catch (error) {

        console.log(error);

    }

}

readData();
```

---

# 21 — Path Module

`path` module file aur directory paths ke saath kaam karne ke liye use hota hai.

```javascript
const path = require("path");
```

---

## path.join()

```javascript
const filePath =
    path.join(
        __dirname,
        "public",
        "index.html"
    );

console.log(filePath);
```

`path.join()` different path parts ko safely combine karta hai.

---

# 22 — `__dirname`

CommonJS modules me:

```javascript
console.log(__dirname);
```

current file ki directory ka absolute path provide karta hai.

---

# 23 — `__filename`

```javascript
console.log(__filename);
```

Current file ka complete path provide karta hai.

---

# 24 — HTTP Module

Node.js ke built-in `http` module se basic web server bana sakte hain.

```javascript
const http = require("http");

const server =
    http.createServer(
        (req, res) => {

            res.write("Hello Node.js");

            res.end();

        }
    );

server.listen(3000, () => {

    console.log(
        "Server running on port 3000"
    );

});
```

Browser:

```text
http://localhost:3000
```

---

# 25 — `req` and `res`

HTTP server me:

```text
req → Request
res → Response
```

Example:

```javascript
const server =
    http.createServer(
        (req, res) => {

            console.log(req.url);

            res.end("Hello");

        }
    );
```

`req.url` requested URL provide karta hai.

---

# 26 — HTTP Methods

Node.js HTTP server me method check kar sakte hain:

```javascript
if (req.method === "GET") {

    res.end("GET Request");

}
```

Common methods:

```text
GET
POST
PUT
PATCH
DELETE
```

---

# 27 — NPM

## Explanation

**NPM = Node Package Manager**

NPM ka use:

* Packages install karne
* Dependencies manage karne
* Scripts run karne
* Project configuration maintain karne

ke liye hota hai.

---

# 28 — npm init

Project initialize karne ke liye:

```bash
npm init
```

Quick initialization:

```bash
npm init -y
```

Isse:

```text
package.json
```

file create hoti hai.

---

# 29 — package.json

`package.json` project ki important information aur dependencies store karta hai.

Example:

```json
{
    "name": "my-app",
    "version": "1.0.0",
    "main": "app.js",
    "scripts": {},
    "dependencies": {}
}
```

---

# 30 — npm install

Package install karne ke liye:

```bash
npm install express
```

Short form:

```bash
npm i express
```

Package `dependencies` me add ho jayega.

---

# 31 — npm install -D

Development dependency install karne ke liye:

```bash
npm install -D nodemon
```

Short form:

```bash
npm i -D nodemon
```

---

# 32 — node_modules

Packages install hone ke baad:

```text
node_modules
```

folder create hota hai.

Iske andar installed packages aur unki dependencies hoti hain.

Normally `node_modules` ko GitHub par upload nahi karte.

`.gitignore`:

```text
node_modules/
```

---

# 33 — package-lock.json

`package-lock.json` installed dependencies ke exact versions/dependency tree ko lock karta hai.

Isse different machines/environments par consistent installation me help milti hai.

---

# 34 — npm scripts

`package.json` me scripts define kar sakte hain.

```json
{
    "scripts": {
        "start": "node app.js"
    }
}
```

Run:

```bash
npm start
```

---

# 35 — Nodemon

Development ke time server code change hone par manually restart karna padta hai.

`nodemon` automatically server restart kar sakta hai.

Install:

```bash
npm install -D nodemon
```

Script:

```json
{
    "scripts": {
        "dev": "nodemon app.js"
    }
}
```

Run:

```bash
npm run dev
```

---

# 36 — Environment Variables

Configuration aur secrets ko code me directly store karne ke bajay environment variables use karna better hota hai.

Example:

```text
PORT=3000
MONGO_URI=your_database_url
JWT_SECRET=your_secret
```

Node.js me:

```javascript
console.log(
    process.env.PORT
);
```

---

# 37 — process Object

Node.js me `process` global object hai.

Example:

```javascript
console.log(process.version);
```

Node.js version show karega.

Arguments:

```javascript
console.log(process.argv);
```

command-line arguments access kar sakte hain.

---

# 38 — Events

Node.js event-driven architecture use karta hai.

Built-in `events` module:

```javascript
const EventEmitter =
    require("events");
```

Example:

```javascript
const EventEmitter =
    require("events");

const emitter =
    new EventEmitter();

emitter.on(
    "login",
    () => {
        console.log(
            "User logged in"
        );
    }
);

emitter.emit("login");
```

Output:

```text
User logged in
```

---

# 39 — EventEmitter

Important methods:

```text
on()
→ Event listener register

emit()
→ Event trigger

once()
→ Sirf ek baar listener execute
```

Example:

```javascript
emitter.once(
    "welcome",
    () => {
        console.log("Welcome");
    }
);

emitter.emit("welcome");
emitter.emit("welcome");
```

`once()` ki wajah se callback sirf ek baar execute hoga.

---

# 40 — Callback

Callback ek function hota hai jo kisi doosre function ko argument ke roop me pass kiya jata hai.

```javascript
function greet(name, callback) {

    console.log(
        "Hello " + name
    );

    callback();

}

greet(
    "Nishar",
    () => {
        console.log("Done");
    }
);
```

---

# 41 — Promise

Promise asynchronous operation ke future result ko represent karta hai.

States:

```text
Pending
Fulfilled
Rejected
```

Example:

```javascript
const promise =
    new Promise(
        (resolve, reject) => {

            resolve("Success");

        }
    );

promise.then(
    (result) => {
        console.log(result);
    }
);
```

---

# 42 — async/await

Asynchronous code ko readable way me likhne ke liye `async/await` use karte hain.

```javascript
async function getData() {

    try {

        const result =
            await promise;

        console.log(result);

    } catch (error) {

        console.log(error);

    }

}

getData();
```

---

# 43 — Error Handling

Synchronous code me:

```javascript
try {

    throw new Error(
        "Something went wrong"
    );

} catch (error) {

    console.log(
        error.message
    );

}
```

Async code me:

```javascript
async function test() {

    try {

        // async operation

    } catch (error) {

        console.log(error);

    }

}
```

---

# 44 — JSON

Node.js applications me APIs ke through JSON data commonly exchange hota hai.

JavaScript object:

```javascript
const user = {
    name: "Nishar",
    age: 26
};
```

JSON string:

```javascript
const jsonData =
    JSON.stringify(user);
```

JSON se object:

```javascript
const objectData =
    JSON.parse(jsonData);
```

---

# 45 — Buffer

Node.js me `Buffer` binary data handle karne ke liye use hota hai.

Example:

```javascript
const buffer =
    Buffer.from("Hello");

console.log(buffer);
```

Buffers useful hain:

* Files
* Images
* Videos
* Network data
* Binary data

ke saath kaam karte waqt.

---

# 46 — Streams

Streams data ko ek saath memory me load karne ke bajay **chunks me process** karne dete hain.

Useful for:

* Large files
* Video
* Network data
* File transfers

Example:

```javascript
const fs = require("fs");

const stream =
    fs.createReadStream(
        "largefile.txt"
    );

stream.on(
    "data",
    (chunk) => {
        console.log(
            chunk.length
        );
    }
);
```

---

# 47 — Stream Types

Node.js me commonly:

```text
Readable
Writable
Duplex
Transform
```

### Readable

Data read karta hai.

### Writable

Data write karta hai.

### Duplex

Read + write dono.

### Transform

Data ko read aur transform karke output deta hai.

---

# 48 — Cluster

Node.js applications ko multiple CPU cores par scale karne ke liye clustering techniques use ki ja sakti hain.

Basic concept:

```text
CPU
│
├── Worker 1
├── Worker 2
├── Worker 3
└── Worker 4
```

Modern production deployments me process managers/platforms bhi scaling handle kar sakte hain.

---

# 49 — Node.js + Express.js

Node.js aur Express.js ko confuse mat karna.

```text
Node.js
↓
Runtime Environment

Express.js
↓
Node.js Web Framework
```

Example:

```javascript
const express =
    require("express");

const app = express();

app.get(
    "/",
    (req, res) => {
        res.send(
            "Hello Express"
        );
    }
);

app.listen(3000);
```

Yahan Express Node.js ke upar run ho raha hai.

---

# 50 — Node.js + MongoDB

Backend application me Node.js database ke saath communicate kar sakta hai.

MERN example:

```text
React
  ↓
Express
  ↓
Node.js
  ↓
MongoDB
```

MongoDB ke saath Mongoose commonly use hota hai.

```bash
npm install mongoose
```

---

# 51 — Node.js + React

Typical MERN application:

```text
React Frontend
       ↓
HTTP Request
       ↓
Express / Node.js
       ↓
MongoDB
       ↓
Response
       ↓
React
```

Example:

```javascript
fetch(
    "http://localhost:3000/users"
)
    .then(res => res.json())
    .then(data => {
        console.log(data);
    });
```

---

# 52 — Node.js Project Structure

Ek basic backend project:

```text
backend/
│
├── controllers/
├── models/
├── routes/
├── middleware/
├── config/
├── utils/
│
├── .env
├── .gitignore
├── app.js
├── server.js
├── package.json
└── package-lock.json
```

---

# 53 — Node.js Important Concepts

```text
Node.js
│
├── Runtime Environment
├── V8 Engine
├── Event Loop
├── Async Programming
├── Non-Blocking I/O
├── Modules
├── CommonJS
├── ES Modules
├── NPM
├── package.json
├── fs
├── path
├── http
├── events
├── Streams
├── Buffer
├── JSON
├── Environment Variables
└── process
```

---

# 54 — Common Mistakes

### 1. Node.js ko programming language samajhna

❌ Wrong:

```text
Node.js is a programming language.
```

✅ Correct:

```text
Node.js is a JavaScript runtime environment.
```

### 2. `node_modules` ko GitHub par push karna

Normally `node_modules` ko `.gitignore` me rakho.

```text
node_modules/
```

### 3. Secrets ko code me rakhna

❌

```javascript
const password = "123456";
```

✅ Environment variables use karo.

### 4. Async code ko unnecessarily blocking banana

I/O operations ke liye asynchronous APIs prefer karo.

---

# 55 — Interview Questions

### Q1. Node.js kya hai?

**Answer:**
Node.js ek JavaScript runtime environment hai jo JavaScript ko browser ke bahar execute karne ki facility provide karta hai.

### Q2. Node.js kis JavaScript engine ka use karta hai?

**Answer:**
Node.js **V8 JavaScript engine** use karta hai.

### Q3. Kya Node.js single-threaded hai?

**Answer:**
JavaScript execution model primarily single main thread par run hota hai, lekin Node.js underlying system aur runtime mechanisms ke through asynchronous I/O aur additional threads/processes ka use kar sakta hai.

### Q4. Event Loop kya hai?

**Answer:**
Event Loop Node.js ke asynchronous operations ke callbacks/tasks ko efficiently schedule aur execute karne me important role play karta hai.

### Q5. Node.js non-blocking kyu kaha jata hai?

**Answer:**
Node.js asynchronous I/O operations ko initiate karke unnecessarily main JavaScript execution ko block nahi karta, jisse I/O-heavy applications efficiently handle ki ja sakti hain.

### Q6. NPM kya hai?

**Answer:**
NPM Node.js ecosystem ka package manager hai, jiska use packages install aur dependencies manage karne ke liye hota hai.

### Q7. `package.json` kya hai?

**Answer:**
Ye project ki metadata, dependencies aur scripts jaise configuration ko define karta hai.

### Q8. `require()` kya karta hai?

**Answer:**
CommonJS modules ko import/load karne ke liye `require()` use hota hai.

### Q9. `module.exports` kya karta hai?

**Answer:**
CommonJS module se values, functions ya objects ko export karne ke liye `module.exports` use hota hai.

### Q10. `fs` module ka use?

**Answer:**
Files aur directories ke saath kaam karne ke liye.

### Q11. `path` module ka use?

**Answer:**
File aur directory paths ko safely construct aur manipulate karne ke liye.

### Q12. `http` module ka use?

**Answer:**
Basic HTTP servers aur HTTP requests/responses handle karne ke liye.

### Q13. Callback kya hai?

**Answer:**
Aisa function jo kisi doosre function ko argument ke roop me pass kiya jata hai aur baad me execute kiya ja sakta hai.

### Q14. Promise kya hai?

**Answer:**
Promise asynchronous operation ke eventual success ya failure ko represent karta hai.

### Q15. `async/await` kyu use karte hain?

**Answer:**
Promises ke saath asynchronous code ko cleaner aur synchronous-looking syntax me likhne ke liye.

---

# 56 — Node.js Quick Revision

```text
Node.js
↓
JavaScript Runtime

V8
↓
JavaScript Engine

NPM
↓
Package Manager

package.json
↓
Project Configuration

require()
↓
CommonJS Import

module.exports
↓
CommonJS Export

fs
↓
File System

path
↓
File Paths

http
↓
HTTP Server

events
↓
Event Handling

Buffer
↓
Binary Data

Streams
↓
Chunk-by-Chunk Data Processing

process
↓
Runtime Information / Environment

Event Loop
↓
Async Task Scheduling

Express.js
↓
Web Framework for Node.js
```

---

# 57 — Node.js Interview ke liye Most Important Topics

```text
1. Node.js kya hai?
2. Node.js vs JavaScript
3. Node.js vs Express.js
4. V8 Engine
5. Event Loop
6. Single-threaded architecture
7. Non-blocking I/O
8. Synchronous vs Asynchronous
9. Callback
10. Promise
11. async/await
12. Modules
13. CommonJS
14. ES Modules
15. NPM
16. package.json
17. node_modules
18. fs module
19. path module
20. http module
21. Events/EventEmitter
22. Streams
23. Buffer
24. Environment Variables
25. Node.js + Express
26. Node.js + MongoDB
27. Node.js + React
```

## Final Learning Flow

```text
JavaScript
     ↓
Node.js
     ↓
NPM + Modules
     ↓
HTTP
     ↓
Express.js
     ↓
REST API
     ↓
MongoDB
     ↓
Authentication
     ↓
MERN Stack
```

**Ye Node.js documentation ko tum apni `.md` file me directly rakh sakte ho.**
