
# JavaScript — Complete Documentation

---

# 01 — Introduction to JavaScript

## Explanation

JavaScript ek **high-level, dynamically typed programming language** hai jo mainly web applications ko interactive banane ke liye use hoti hai.

JavaScript ka use:

```text
Web Development
Frontend
Backend (Node.js)
React
API Development
Server-side Applications
Automation
Full Stack Development
```

---

## ⭐ Interview Important

```text
JavaScript -> Programming Language

React -> JavaScript Library

Node.js -> JavaScript Runtime Environment
```

---

# 02 — JavaScript ko HTML me Add Karna

## Internal JavaScript

```html
<script>
    console.log("Hello JavaScript");
</script>
```

## External JavaScript

HTML:

```html
<script src="script.js"></script>
```

JavaScript:

```javascript
console.log("Hello JavaScript");
```

---

# 03 — console.log()

```javascript
console.log("Hello World");
```

Multiple values:

```javascript
let name = "Nishar";
let age = 26;

console.log(name, age);
```

---

## ⭐ Interview Important

```text
console.log()
-> Console me output display karta hai.
```

---

# 04 — Variables

JavaScript me variables declare karne ke three common ways:

```javascript
var
let
const
```

---

## let

```javascript
let age = 26;

age = 27;
```

`let` variable ko later reassign kar sakte hain.

---

## const

```javascript
const pi = 3.14;
```

Normally `const` variable ko reassign nahi kar sakte.

```javascript
const age = 26;

// age = 27; ❌
```

---

## var

```javascript
var name = "Nishar";

name = "Ali";
```

`var` older JavaScript code me commonly milta hai.

---

# 05 — var vs let vs const

| Feature              | var             | let | const |
| -------------------- | --------------- | --- | ----- |
| Reassign             | Yes             | Yes | No    |
| Redeclare same scope | Yes             | No  | No    |
| Block scoped         | No              | Yes | Yes   |
| Modern JS            | Avoid generally | Yes | Yes   |

---

## ⭐ Interview Important

> Modern JavaScript me generally `let` aur `const` use karte hain. `const` default choice hota hai jab reassignment ki zarurat na ho.

---

# 06 — Data Types

JavaScript ke common data types:

```text
String
Number
Boolean
Undefined
Null
BigInt
Symbol
Object
```

---

## String

```javascript
let name = "Nishar";
```

## Number

```javascript
let age = 26;
let price = 99.5;
```

## Boolean

```javascript
let isLoggedIn = true;
```

## Undefined

```javascript
let x;

console.log(x);
```

## Null

```javascript
let data = null;
```

---

# 07 — typeof

```javascript
let age = 26;

console.log(typeof age);
```

Output:

```text
number
```

Examples:

```javascript
typeof "Hello";     // string
typeof 100;         // number
typeof true;        // boolean
typeof undefined;   // undefined
```

---

## ⭐ Interview Question

### `typeof null` kya return karta hai?

```javascript
typeof null
```

Output:

```text
object
```

Ye JavaScript ka well-known historical quirk hai.

---

# 08 — Operators

## Arithmetic Operators

```javascript
let a = 10;
let b = 3;

a + b
a - b
a * b
a / b
a % b
a ** b
```

| Operator | Meaning        |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `%`      | Remainder      |
| `**`     | Power          |

---

# 09 — Assignment Operators

```javascript
let x = 10;

x += 5;
x -= 2;
x *= 2;
x /= 2;
x %= 2;
```

Example:

```javascript
x += 5;
```

Same as:

```javascript
x = x + 5;
```

---

# 10 — Comparison Operators

```javascript
a == b
a === b
a != b
a !== b
a > b
a < b
a >= b
a <= b
```

---

# 11 — `==` vs `===`

## `==`

Loose equality:

```javascript
5 == "5";
```

Result:

```text
true
```

## `===`

Strict equality:

```javascript
5 === "5";
```

Result:

```text
false
```

---

## ⭐ Interview Important

```text
== 
-> Value comparison with type coercion.

===
-> Value + type comparison.
```

**Modern JavaScript me generally `===` prefer kiya jata hai.**

---

# 12 — Logical Operators

## AND

```javascript
true && true
```

## OR

```javascript
true || false
```

## NOT

```javascript
!true
```

---

## ⭐ Interview Important

```text
&& -> AND
|| -> OR
!  -> NOT
```

---

# 13 — if Statement

```javascript
let age = 20;

if (age >= 18) {
    console.log("Adult");
}
```

---

# 14 — if-else

```javascript
let age = 16;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Minor");
}
```

---

# 15 — if-else-if

```javascript
let marks = 75;

if (marks >= 80) {
    console.log("A");
} else if (marks >= 60) {
    console.log("B");
} else if (marks >= 40) {
    console.log("C");
} else {
    console.log("Fail");
}
```

---

# 16 — Ternary Operator

```javascript
let age = 20;

let result =
    age >= 18
        ? "Adult"
        : "Minor";
```

Syntax:

```javascript
condition ? trueValue : falseValue
```

---

# 17 — Switch

```javascript
let day = 2;

switch (day) {

    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    default:
        console.log("Invalid day");
}
```

---

## ⭐ Interview Important

`break` ke bina execution next cases me continue kar sakta hai.

---

# 18 — for Loop

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

Output:

```text
0
1
2
3
4
```

---

# 19 — while Loop

```javascript
let i = 1;

while (i <= 5) {

    console.log(i);

    i++;
}
```

---

# 20 — do...while

```javascript
let i = 1;

do {

    console.log(i);

    i++;

} while (i <= 5);
```

---

## ⭐ Interview Important

`do...while` loop minimum **ek baar execute** hota hai, chahe condition initially false ho.

---

# 21 — break

```javascript
for (let i = 0; i < 10; i++) {

    if (i === 5) {
        break;
    }

    console.log(i);
}
```

`break` loop ko stop karta hai.

---

# 22 — continue

```javascript
for (let i = 0; i < 5; i++) {

    if (i === 2) {
        continue;
    }

    console.log(i);
}
```

`continue` current iteration skip karta hai.

---

# 23 — Strings

```javascript
let name = "Nishar";
```

String quotes:

```javascript
"Hello"
'Hello'
`Hello`
```

---

# 24 — String Length

```javascript
let name = "Nishar";

console.log(name.length);
```

---

# 25 — String Indexing

```javascript
let name = "Nishar";

console.log(name[0]);
console.log(name[1]);
```

Output:

```text
N
i
```

---

# 26 — String Methods

## toUpperCase()

```javascript
name.toUpperCase();
```

## toLowerCase()

```javascript
name.toLowerCase();
```

## trim()

```javascript
name.trim();
```

## includes()

```javascript
name.includes("N");
```

## startsWith()

```javascript
name.startsWith("N");
```

## endsWith()

```javascript
name.endsWith("r");
```

---

# 27 — slice()

```javascript
let text = "JavaScript";

console.log(
    text.slice(0, 4)
);
```

Output:

```text
Java
```

---

# 28 — substring()

```javascript
let text = "JavaScript";

text.substring(0, 4);
```

---

# 29 — replace()

```javascript
let text = "Hello World";

text.replace("World", "JavaScript");
```

---

# 30 — split()

```javascript
let text = "Apple,Banana,Mango";

let result = text.split(",");

console.log(result);
```

Output:

```text
["Apple", "Banana", "Mango"]
```

---

# 31 — Template Literals

```javascript
let name = "Nishar";
let age = 26;

console.log(
    `My name is ${name} and my age is ${age}`
);
```

---

## ⭐ Interview Important

Template literals backticks `` ` ` `` use karte hain.

Variables ko `${}` ke andar insert karte hain.

---

# 32 — Arrays

```javascript
let fruits = [
    "Apple",
    "Banana",
    "Mango"
];
```

---

## Array Index

```javascript
fruits[0];
fruits[1];
```

---

# 33 — Array Length

```javascript
fruits.length;
```

---

# 34 — Array Methods

## push()

```javascript
fruits.push("Orange");
```

End me element add karta hai.

---

## pop()

```javascript
fruits.pop();
```

Last element remove karta hai.

---

## unshift()

```javascript
fruits.unshift("Grapes");
```

Beginning me element add karta hai.

---

## shift()

```javascript
fruits.shift();
```

First element remove karta hai.

---

# 35 — splice()

```javascript
let numbers = [
    10,
    20,
    30,
    40
];

numbers.splice(1, 1);
```

---

## Explanation

```text
splice(start, deleteCount)
```

Array ke elements ko add/remove/replace kar sakta hai.

---

# 36 — slice() Array

```javascript
let numbers = [
    10,
    20,
    30,
    40
];

let result =
    numbers.slice(1, 3);
```

Original array ko generally modify nahi karta.

---

# 37 — indexOf()

```javascript
let fruits = [
    "Apple",
    "Banana",
    "Mango"
];

fruits.indexOf("Banana");
```

---

# 38 — includes()

```javascript
fruits.includes("Mango");
```

Result:

```text
true
```

---

# 39 — forEach()

```javascript
let numbers = [
    10,
    20,
    30
];

numbers.forEach(
    function (number) {
        console.log(number);
    }
);
```

---

## ⭐ Interview Important

`forEach()` array ke har element par function execute karta hai.

---

# 40 — map()

```javascript
let numbers = [
    1,
    2,
    3,
    4
];

let squares =
    numbers.map(
        function (number) {
            return number * number;
        }
    );
```

---

## ⭐ Interview Important

`map()` ek **new array** return karta hai.

---

# 41 — filter()

```javascript
let numbers = [
    10,
    15,
    20,
    25,
    30
];

let result =
    numbers.filter(
        function (number) {
            return number > 20;
        }
    );
```

---

## Explanation

Condition `true` hone wale elements ka new array return karta hai.

---

# 42 — find()

```javascript
let users = [
    { id: 1, name: "Ali" },
    { id: 2, name: "Aman" }
];

let user =
    users.find(
        user => user.id === 2
    );
```

---

## ⭐ Important

`find()` first matching element return karta hai.

---

# 43 — findIndex()

```javascript
let numbers = [
    10,
    20,
    30
];

numbers.findIndex(
    number => number === 20
);
```

---

# 44 — reduce()

```javascript
let numbers = [
    10,
    20,
    30
];

let total =
    numbers.reduce(
        (sum, number) =>
            sum + number,
        0
    );
```

Result:

```text
60
```

---

## ⭐ Interview Important

`reduce()` array ko ek single accumulated value me convert karne ke liye commonly use hota hai.

---

# 45 — sort()

```javascript
let numbers = [
    30,
    10,
    20
];

numbers.sort(
    (a, b) => a - b
);
```

Ascending order.

Descending:

```javascript
numbers.sort(
    (a, b) => b - a
);
```

---

# 46 — Object

```javascript
const student = {

    name: "Nishar",

    age: 26,

    city: "Delhi"
};
```

---

# 47 — Object Properties Access

## Dot notation

```javascript
student.name;
```

## Bracket notation

```javascript
student["name"];
```

---

# 48 — Object Update

```javascript
student.age = 27;
```

Add property:

```javascript
student.salary = 30000;
```

Delete:

```javascript
delete student.city;
```

---

# 49 — Object Methods

```javascript
const user = {

    name: "Nishar",

    greet: function () {
        console.log("Hello");
    }
};

user.greet();
```

---

# 50 — Destructuring

## Array Destructuring

```javascript
const numbers = [
    10,
    20
];

const [a, b] = numbers;
```

---

## Object Destructuring

```javascript
const user = {
    name: "Nishar",
    age: 26
};

const {
    name,
    age
} = user;
```

---

## ⭐ Interview Important

Destructuring se array/object se values ko easily variables me extract kar sakte hain.

---

# 51 — Spread Operator

```javascript
const arr1 = [
    1,
    2,
    3
];

const arr2 = [
    ...arr1,
    4,
    5
];
```

---

## Object Spread

```javascript
const user = {
    name: "Nishar"
};

const updatedUser = {
    ...user,
    age: 26
};
```

---

## ⭐ Interview Important

`...` spread operator existing iterable/object values ko expand/copy karne ke liye commonly use hota hai.

---

# 52 — Rest Operator

```javascript
function add(...numbers) {

    return numbers.reduce(
        (sum, num) =>
            sum + num,
        0
    );
}
```

---

## Spread vs Rest

```text
Spread
-> Values ko expand karta hai.

Rest
-> Multiple values ko collect karta hai.
```

---

# 53 — Functions

## Normal Function

```javascript
function greet() {

    console.log("Hello");
}

greet();
```

---

# 54 — Function Parameters

```javascript
function greet(name) {

    console.log(
        `Hello ${name}`
    );
}

greet("Nishar");
```

---

# 55 — Return

```javascript
function add(a, b) {

    return a + b;
}

let result =
    add(10, 20);
```

---

# 56 — Default Parameters

```javascript
function greet(
    name = "User"
) {

    console.log(
        `Hello ${name}`
    );
}
```

---

# 57 — Arrow Function

```javascript
const add = (a, b) => {
    return a + b;
};
```

Short form:

```javascript
const add = (a, b) =>
    a + b;
```

---

## ⭐ Interview Important

Arrow function ka syntax concise hota hai aur iska `this` behavior normal function se different hota hai.

---

# 58 — Callback Function

Ek function ko doosre function ke argument ke roop me pass karna callback ka common example hai.

```javascript
function greet(
    name,
    callback
) {

    console.log(
        `Hello ${name}`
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

# 59 — Higher-Order Function

Jo function:

* doosre function ko argument leta hai, ya
* function return karta hai

use higher-order function kaha jata hai.

Example:

```javascript
numbers.map(
    number => number * 2
);
```

---

# 60 — Scope

JavaScript me important scopes:

```text
Global Scope
Function Scope
Block Scope
```

---

# 61 — Block Scope

```javascript
if (true) {

    let x = 10;

    const y = 20;
}
```

`let` aur `const` block scoped hote hain.

---

# 62 — Hoisting

JavaScript declarations ko execution se pehle process karta hai; behavior declaration ke type par depend karta hai.

Example:

```javascript
console.log(x);

var x = 10;
```

`var` declaration hoisted hoti hai, lekin initialization baad me hoti hai.

---

## ⭐ Interview Important

`let` aur `const` bhi hoisted hote hain, lekin initialization se pehle unhe access karne par **Temporal Dead Zone (TDZ)** ki wajah se error hota hai.

---

# 63 — Temporal Dead Zone

```javascript
console.log(name);

let name = "Nishar";
```

Ye error dega because `name` initialization se pehle TDZ me hai.

---

# 64 — Closures

```javascript
function outer() {

    let count = 0;

    return function inner() {

        count++;

        return count;
    };
}

const counter =
    outer();

counter();
counter();
```

---

## ⭐ Interview Important

> Closure tab hota hai jab inner function apne outer lexical scope ke variables ko remember/access karta rehta hai, even after outer function execution complete ho jaye.

---

# 65 — `this`

`this` ki value execution context par depend karti hai.

Object example:

```javascript
const user = {

    name: "Nishar",

    greet() {

        console.log(this.name);
    }
};

user.greet();
```

---

# 66 — Arrow Function and `this`

Arrow functions ka apna `this` nahi hota; ye surrounding lexical scope ka `this` use karte hain.

---

## ⭐ Interview Important

Normal function aur arrow function ke `this` behavior ko interview me commonly poocha jata hai.

---

# 67 — Constructor Function

```javascript
function User(name) {

    this.name = name;
}

const user1 =
    new User("Nishar");
```

Modern JavaScript me classes bhi commonly use hoti hain.

---

# 68 — Classes

```javascript
class User {

    constructor(name) {
        this.name = name;
    }

    greet() {
        console.log(
            `Hello ${this.name}`
        );
    }
}

const user =
    new User("Nishar");

user.greet();
```

---

# 69 — Inheritance

```javascript
class Animal {

    speak() {
        console.log("Animal sound");
    }
}

class Dog extends Animal {

    bark() {
        console.log("Bark");
    }
}
```

---

# 70 — Modules

## Export

```javascript
export const name =
    "Nishar";
```

## Import

```javascript
import { name }
from "./user.js";
```

---

## Default Export

```javascript
export default function greet() {

    console.log("Hello");
}
```

Import:

```javascript
import greet
from "./user.js";
```

---

# 71 — JSON

JSON ka full form:

```text
JavaScript Object Notation
```

Example:

```javascript
const user = {

    name: "Nishar",

    age: 26
};
```

---

# 72 — JSON.stringify()

Object ko JSON string me convert karta hai.

```javascript
const user = {
    name: "Nishar",
    age: 26
};

const jsonData =
    JSON.stringify(user);
```

---

# 73 — JSON.parse()

JSON string ko JavaScript object me convert karta hai.

```javascript
const data =
    '{"name":"Nishar","age":26}';

const user =
    JSON.parse(data);
```

---

# 74 — DOM

DOM ka full form:

```text
Document Object Model
```

Browser HTML document ko object/tree structure ke form me represent karta hai.

---

# 75 — getElementById()

HTML:

```html
<h1 id="title">
    Hello
</h1>
```

JavaScript:

```javascript
const title =
    document.getElementById("title");
```

---

# 76 — querySelector()

```javascript
const element =
    document.querySelector("#title");
```

Class:

```javascript
document.querySelector(".box");
```

---

# 77 — querySelectorAll()

```javascript
const elements =
    document.querySelectorAll(".box");
```

Multiple matching elements select karta hai.

---

# 78 — textContent

```javascript
const title =
    document.querySelector("#title");

title.textContent =
    "Hello JavaScript";
```

---

# 79 — innerHTML

```javascript
element.innerHTML =
    "<b>Hello</b>";
```

---

## ⚠️ Important

User-controlled untrusted HTML ko directly `innerHTML` me insert karna security risk create kar sakta hai, including XSS.

---

# 80 — CSS Manipulation

```javascript
element.style.color =
    "red";

element.style.backgroundColor =
    "black";
```

---

# 81 — classList

Add:

```javascript
element.classList.add(
    "active"
);
```

Remove:

```javascript
element.classList.remove(
    "active"
);
```

Toggle:

```javascript
element.classList.toggle(
    "active"
);
```

---

# 82 — Creating Elements

```javascript
const p =
    document.createElement("p");

p.textContent =
    "Hello JavaScript";

document.body.appendChild(p);
```

---

# 83 — Events

```javascript
const button =
    document.querySelector(
        "#btn"
    );

button.addEventListener(
    "click",
    function () {

        console.log(
            "Button clicked"
        );
    }
);
```

---

# 84 — Common DOM Events

```text
click
submit
change
input
keydown
keyup
mouseover
mouseout
mouseenter
mouseleave
load
```

---

# 85 — Event Object

```javascript
button.addEventListener(
    "click",
    function (event) {

        console.log(event);
    }
);
```

---

# 86 — Event Bubbling

Agar child element par event trigger hota hai, to event parent elements ki taraf propagate kar sakta hai.

```text
Child
 ↓
Parent
 ↓
Grandparent
```

---

# 87 — Event Delegation

Parent element par event listener laga kar multiple child elements ke events handle karna event delegation ka common pattern hai.

```javascript
list.addEventListener(
    "click",
    function (event) {

        if (
            event.target.tagName ===
            "LI"
        ) {
            console.log(
                event.target.textContent
            );
        }
    }
);
```

---

# 88 — setTimeout()

```javascript
setTimeout(
    function () {

        console.log("Hello");

    },
    2000
);
```

2 seconds baad function execute hoga.

---

# 89 — setInterval()

```javascript
setInterval(
    function () {

        console.log("Hello");

    },
    1000
);
```

Har 1 second me execute hoga.

---

# 90 — clearInterval()

```javascript
const timer =
    setInterval(
        () => {
            console.log("Hello");
        },
        1000
    );

clearInterval(timer);
```

---

# 91 — Synchronous JavaScript

Normally JavaScript statements execution order me run hote hain.

```javascript
console.log("A");
console.log("B");
console.log("C");
```

Output:

```text
A
B
C
```

---

# 92 — Asynchronous JavaScript

Asynchronous operations ka result later mil sakta hai.

Examples:

```text
setTimeout()
API Requests
Promises
File Operations
Event-based operations
```

---

# 93 — Promise

Promise asynchronous operation ka eventual result represent karta hai.

States:

```text
pending
fulfilled
rejected
```

Example:

```javascript
const promise =
    new Promise(
        (resolve, reject) => {

            resolve("Success");

        }
    );
```

---

# 94 — then()

```javascript
promise.then(
    result => {
        console.log(result);
    }
);
```

---

# 95 — catch()

```javascript
promise
    .then(result => {
        console.log(result);
    })
    .catch(error => {
        console.log(error);
    });
```

---

# 96 — async/await

```javascript
async function getData() {

    const result =
        await promise;

    console.log(result);
}
```

---

## ⭐ Interview Important

```text
async
-> Function ko Promise-returning function banata hai.

await
-> Promise ke result ko wait karne ka cleaner syntax provide karta hai.
```

---

# 97 — try/catch with async/await

```javascript
async function getData() {

    try {

        const response =
            await fetch(
                "https://api.example.com/users"
            );

        const data =
            await response.json();

        console.log(data);

    } catch (error) {

        console.log(error);
    }
}
```

---

# 98 — Fetch API

```javascript
fetch(
    "https://api.example.com/users"
)
    .then(response =>
        response.json()
    )
    .then(data =>
        console.log(data)
    )
    .catch(error =>
        console.log(error)
    );
```

---

## ⭐ Important

`fetch()` HTTP request karne ke liye browser ka built-in API hai.

---

# 99 — GET Request

```javascript
const response =
    await fetch(
        "https://api.example.com/users"
    );
```

---

# 100 — POST Request

```javascript
const response =
    await fetch(
        "https://api.example.com/users",
        {
            method: "POST",

            headers: {
                "Content-Type":
                    "application/json"
            },

            body: JSON.stringify({
                name: "Nishar",
                age: 26
            })
        }
    );
```

---

# 101 — Error Handling

```javascript
try {

    const response =
        await fetch(url);

    if (!response.ok) {
        throw new Error(
            "Request failed"
        );
    }

    const data =
        await response.json();

} catch (error) {

    console.log(
        error.message
    );
}
```

---

# 102 — Optional Chaining

```javascript
const city =
    user?.address?.city;
```

Agar intermediate property missing ho, to error ke instead `undefined` mil sakta hai.

---

# 103 — Nullish Coalescing

```javascript
const name =
    userName ?? "Guest";
```

`??` tab right-side value use karta hai jab left side `null` ya `undefined` ho.

---

# 104 — Logical OR vs Nullish Coalescing

```javascript
0 || 100
```

Result:

```text
100
```

But:

```javascript
0 ?? 100
```

Result:

```text
0
```

---

## ⭐ Interview Important

```text
|| 
-> Falsy values ko consider karta hai.

??
-> Only null/undefined ko consider karta hai.
```

---

# 105 — Error Handling

```javascript
try {

    // risky code

} catch (error) {

    console.log(error);

} finally {

    console.log(
        "Always runs"
    );
}
```

---

# 106 — throw

```javascript
function checkAge(age) {

    if (age < 18) {

        throw new Error(
            "Not eligible"
        );
    }

    return true;
}
```

---

# 107 — Local Storage

Store:

```javascript
localStorage.setItem(
    "name",
    "Nishar"
);
```

Get:

```javascript
localStorage.getItem(
    "name"
);
```

Remove:

```javascript
localStorage.removeItem(
    "name"
);
```

Clear:

```javascript
localStorage.clear();
```

---

# 108 — Session Storage

```javascript
sessionStorage.setItem(
    "name",
    "Nishar"
);
```

Session storage browser session ke context me data store karta hai.

---

# 109 — Storing Object in localStorage

```javascript
const user = {
    name: "Nishar",
    age: 26
};

localStorage.setItem(
    "user",
    JSON.stringify(user)
);
```

Get:

```javascript
const data =
    JSON.parse(
        localStorage.getItem("user")
    );
```

---

# 110 — ES6 Features

Important modern JavaScript features:

```text
let
const
Arrow Functions
Template Literals
Destructuring
Spread Operator
Rest Operator
Default Parameters
Classes
Modules
Promises
async/await
Optional Chaining
Nullish Coalescing
```

---

# 111 — ⭐ JavaScript Interview Questions

### Q1. JavaScript kya hai?

**Answer:**
JavaScript ek high-level programming language hai jo web applications ko interactive banane ke liye widely use hoti hai.

---

### Q2. `var`, `let`, `const` me difference?

```text
var
-> Function scoped

let
-> Block scoped

const
-> Block scoped + reassignment not allowed
```

---

### Q3. `==` aur `===` me difference?

```text
==  -> Loose equality
=== -> Strict equality
```

---

### Q4. `null` aur `undefined` me difference?

```text
undefined
-> Value assign nahi hui / value unavailable.

null
-> Intentionally empty value.
```

---

### Q5. Array aur Object me difference?

```text
Array
-> Ordered collection.

Object
-> Key-value collection.
```

---

### Q6. map() aur forEach() me difference?

```text
map()
-> New array return karta hai.

forEach()
-> Iteration perform karta hai,
   generally new array return nahi karta.
```

---

### Q7. map() aur filter() me difference?

```text
map()
-> Har element ko transform karta hai.

filter()
-> Condition ke basis par elements select karta hai.
```

---

### Q8. `slice()` aur `splice()` me difference?

```text
slice()
-> Portion copy karta hai.
-> Original array generally unchanged.

splice()
-> Array ko modify karta hai.
-> Add/remove/replace kar sakta hai.
```

---

### Q9. Promise kya hai?

**Answer:**
Promise asynchronous operation ke future result ko represent karta hai.

---

### Q10. async/await kya hai?

**Answer:**
Promises ke saath asynchronous code ko readable synchronous-style syntax me likhne ka mechanism hai.

---

### Q11. Closure kya hai?

**Answer:**
Closure me inner function apne outer lexical scope ke variables ko remember/access kar sakta hai.

---

### Q12. Hoisting kya hai?

**Answer:**
JavaScript execution se pehle declarations ko process karta hai. `var`, `let`, `const`, functions ka behavior different hota hai.

---

### Q13. DOM kya hai?

**Answer:**
DOM HTML document ka object-based representation hai jise JavaScript ke through access aur manipulate kiya ja sakta hai.

---

### Q14. Event bubbling kya hai?

**Answer:**
Event child element se parent elements ki taraf propagate ho sakta hai.

---

### Q15. `this` kya hai?

**Answer:**
`this` ek contextual keyword hai jiska value function ko kis context me call kiya gaya hai, us par depend karta hai; arrow functions lexical `this` use karti hain.

---

### Q16. Spread aur Rest operator me difference?

```text
Spread
-> Expand

Rest
-> Collect
```

---

### Q17. localStorage aur sessionStorage me difference?

```text
localStorage
-> Data browser me persist karta hai.

sessionStorage
-> Data current browser tab/session ke context tak rehta hai.
```

---

### Q18. `async` function kya return karta hai?

**Answer:**
`async` function hamesha Promise return karta hai.

---

# 112 — 🎯 JavaScript for React

React seekhne se pehle ye JavaScript concepts **strong hone chahiye**:

```text
✅ let / const
✅ Functions
✅ Arrow Functions
✅ Template Literals
✅ Arrays
✅ Objects
✅ map()
✅ filter()
✅ find()
✅ reduce()
✅ forEach()
✅ Destructuring
✅ Spread Operator
✅ Rest Operator
✅ Ternary Operator
✅ Modules
✅ Promises
✅ async/await
✅ fetch()
✅ JSON
✅ Optional Chaining
✅ Nullish Coalescing
```

---

# 113 — 🎯 JavaScript → React Connection

```text
JavaScript
     ↓
Variables
     ↓
Functions
     ↓
Arrays
     ↓
Objects
     ↓
map()
     ↓
Destructuring
     ↓
Spread Operator
     ↓
Arrow Functions
     ↓
Promises
     ↓
async/await
     ↓
fetch/API
     ↓
React
     ↓
Components
     ↓
Props
     ↓
State
     ↓
Hooks
```

---

# 114 — 🚀 JavaScript Practice Topics

Documentation ke baad in topics par coding practice karo:

```text
1. Variables & Data Types
2. Operators
3. if-else
4. Loops
5. Strings
6. Arrays
7. Objects
8. Functions
9. Arrow Functions
10. map()
11. filter()
12. reduce()
13. find()
14. Destructuring
15. Spread / Rest
16. DOM
17. Events
18. Local Storage
19. Promises
20. async/await
21. Fetch API
22. ES6+
```

---

# 115 — ⭐ Final JavaScript Revision

```text
JavaScript
│
├── Basics
│   ├── Variables
│   ├── Data Types
│   ├── Operators
│   └── Type Conversion
│
├── Control Flow
│   ├── if
│   ├── else
│   ├── switch
│   ├── for
│   ├── while
│   └── do while
│
├── Strings
│   ├── slice
│   ├── substring
│   ├── replace
│   ├── split
│   └── template literals
│
├── Arrays
│   ├── push
│   ├── pop
│   ├── shift
│   ├── unshift
│   ├── slice
│   ├── splice
│   ├── map
│   ├── filter
│   ├── find
│   ├── reduce
│   └── forEach
│
├── Objects
│   ├── Properties
│   ├── Methods
│   └── Destructuring
│
├── Functions
│   ├── Normal Function
│   ├── Arrow Function
│   ├── Callback
│   └── Higher Order Function
│
├── ES6+
│   ├── let / const
│   ├── Destructuring
│   ├── Spread
│   ├── Rest
│   ├── Modules
│   └── Classes
│
├── Advanced JS
│   ├── Scope
│   ├── Hoisting
│   ├── Closure
│   ├── this
│   └── Event Loop
│
├── DOM
│   ├── Select Elements
│   ├── Events
│   ├── Manipulation
│   └── Event Delegation
│
├── Async JavaScript
│   ├── Callback
│   ├── Promise
│   ├── async/await
│   └── Fetch API
│
└── Browser
    ├── localStorage
    ├── sessionStorage
    └── JSON
```

---

# END — JAVASCRIPT COMPLETE DOCUMENTATION
