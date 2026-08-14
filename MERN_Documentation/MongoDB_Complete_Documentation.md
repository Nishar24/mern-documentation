# MongoDB — Complete Documentation

> **Format:** Hinglish Explanation → Syntax → Example → Code Explanation → Important Points → Interview Questions
> **Level:** Beginner → Intermediate → MERN Development

---

# 01 — Introduction to MongoDB

## Explanation

**MongoDB** ek **NoSQL, document-oriented database** hai.

Traditional SQL databases me data **tables, rows aur columns** me store hota hai.

MongoDB me data:

```text
Database
   ↓
Collection
   ↓
Document
   ↓
Fields
```

me store hota hai.

### SQL vs MongoDB

| SQL         | MongoDB                    |
| ----------- | -------------------------- |
| Database    | Database                   |
| Table       | Collection                 |
| Row         | Document                   |
| Column      | Field                      |
| Primary Key | `_id`                      |
| JOIN        | `$lookup` / embedding etc. |

---

# 02 — MongoDB Data Structure

MongoDB ka structure:

```text
MongoDB
│
├── Database
│   │
│   ├── Collection
│   │   ├── Document
│   │   ├── Document
│   │   └── Document
│   │
│   └── Collection
│
└── Database
```

Example:

```text
school
│
├── students
│   ├── { name: "Ali", age: 20 }
│   ├── { name: "Rahul", age: 21 }
│   └── { name: "Sara", age: 19 }
│
└── teachers
```

---

# 03 — Document

MongoDB me individual record ko **Document** kehte hain.

Example:

```javascript
{
    name: "Nishar",
    age: 26,
    city: "Delhi"
}
```

Ye JSON jaisa dikhta hai.

Actually MongoDB internally **BSON (Binary JSON)** format use karta hai.

---

# 04 — Collection

Collection ko SQL database ki **table** ke equivalent samajh sakte ho.

Example:

```text
Database: company

Collection:
users
products
orders
employees
```

`users` collection me multiple user documents honge.

---

# 05 — MongoDB Install / Setup

MongoDB use karne ke common options:

### MongoDB Community Server

Local computer par MongoDB run kar sakte ho.

### MongoDB Atlas

Cloud-based MongoDB service hai.

MERN projects me MongoDB Atlas commonly use kiya jata hai.

---

# 06 — MongoDB Shell

MongoDB ke saath interact karne ke liye MongoDB Shell (`mongosh`) use kar sakte ho.

Terminal me:

```bash
mongosh
```

Agar connection successful hai to MongoDB shell open ho jayega.

---

# 07 — Show Databases

```javascript
show dbs
```

Ye available databases show karta hai.

---

# 08 — Create / Switch Database

```javascript
use college
```

Isse `college` database select ho jayega.

> MongoDB database generally tab persist hota hai jab usme data create/store kiya jata hai.

---

# 09 — Current Database Check

```javascript
db
```

Output:

```text
college
```

---

# 10 — Show Collections

```javascript
show collections
```

Current database ki collections show karega.

---

# 11 — Create Collection

```javascript
db.createCollection("students")
```

Output:

```text
{ ok: 1 }
```

Ab:

```text
students
```

collection create ho gayi.

---

# 12 — Insert One Document

```javascript
db.students.insertOne({
    name: "Nishar",
    age: 26,
    city: "Delhi"
})
```

MongoDB automatically `_id` generate karega.

Example:

```javascript
{
    _id: ObjectId("..."),
    name: "Nishar",
    age: 26,
    city: "Delhi"
}
```

---

# 13 — `_id`

MongoDB har document ke liye default unique identifier create karta hai:

```javascript
_id
```

Example:

```javascript
{
    _id: ObjectId("64f..."),
    name: "Nishar"
}
```

`_id` normally document ko uniquely identify karta hai.

---

# 14 — Insert Many Documents

Multiple documents insert karne ke liye:

```javascript
db.students.insertMany([
    {
        name: "Ali",
        age: 20,
        city: "Delhi"
    },
    {
        name: "Rahul",
        age: 21,
        city: "Mumbai"
    },
    {
        name: "Sara",
        age: 19,
        city: "Patna"
    }
])
```

---

# 15 — Read Data

Collection ke saare documents:

```javascript
db.students.find()
```

Readable format:

```javascript
db.students.find().pretty()
```

---

# 16 — Find One Document

```javascript
db.students.findOne()
```

Ye matching collection ka ek document return karta hai.

---

# 17 — Find with Condition

Example:

```javascript
db.students.find({
    city: "Delhi"
})
```

Isse Delhi wale students milenge.

---

# 18 — Find by Age

```javascript
db.students.find({
    age: 20
})
```

Age `20` wale documents return honge.

---

# 19 — Comparison Operators

MongoDB me comparison operators use kar sakte hain.

| Operator | Meaning               |
| -------- | --------------------- |
| `$gt`    | Greater than          |
| `$gte`   | Greater than or equal |
| `$lt`    | Less than             |
| `$lte`   | Less than or equal    |
| `$eq`    | Equal                 |
| `$ne`    | Not equal             |
| `$in`    | Given values me       |
| `$nin`   | Given values me nahi  |

---

# 20 — `$gt`

Age 20 se greater:

```javascript
db.students.find({
    age: {
        $gt: 20
    }
})
```

---

# 21 — `$gte`

Age 20 ya usse greater:

```javascript
db.students.find({
    age: {
        $gte: 20
    }
})
```

---

# 22 — `$lt`

Age 20 se less:

```javascript
db.students.find({
    age: {
        $lt: 20
    }
})
```

---

# 23 — `$lte`

Age 20 ya usse less:

```javascript
db.students.find({
    age: {
        $lte: 20
    }
})
```

---

# 24 — `$ne`

Delhi ko chhodkar:

```javascript
db.students.find({
    city: {
        $ne: "Delhi"
    }
})
```

---

# 25 — `$in`

Multiple possible values:

```javascript
db.students.find({
    city: {
        $in: ["Delhi", "Patna"]
    }
})
```

Delhi ya Patna wale students milenge.

---

# 26 — `$nin`

```javascript
db.students.find({
    city: {
        $nin: ["Delhi", "Patna"]
    }
})
```

Delhi aur Patna ko chhodkar baaki documents milenge.

---

# 27 — Logical Operators

Important logical operators:

```text
$and
$or
$not
$nor
```

---

# 28 — `$and`

Example:

```javascript
db.students.find({
    $and: [
        { age: { $gte: 20 } },
        { city: "Delhi" }
    ]
})
```

Dono conditions true honi chahiye.

---

# 29 — `$or`

```javascript
db.students.find({
    $or: [
        { city: "Delhi" },
        { city: "Patna" }
    ]
})
```

Koi bhi ek condition true ho to document match karega.

---

# 30 — Multiple Conditions

MongoDB me same object ke andar multiple conditions likh sakte ho:

```javascript
db.students.find({
    age: { $gte: 20 },
    city: "Delhi"
})
```

Ye implicitly **AND** condition hai.

---

# 31 — Projection

Agar sirf kuch fields chahiye:

```javascript
db.students.find(
    {},
    {
        name: 1,
        city: 1
    }
)
```

`1` ka meaning field include karna.

---

## Exclude Fields

```javascript
db.students.find(
    {},
    {
        age: 0
    }
)
```

`age` field exclude hogi.

---

# 32 — Sort

Ascending:

```javascript
db.students.find().sort({
    age: 1
})
```

Descending:

```javascript
db.students.find().sort({
    age: -1
})
```

```text
1  → Ascending
-1 → Descending
```

---

# 33 — Limit

Sirf 5 documents:

```javascript
db.students.find().limit(5)
```

---

# 34 — Skip

First 5 documents skip:

```javascript
db.students.find().skip(5)
```

Pagination me `skip()` aur `limit()` commonly use hote hain.

---

# 35 — Count Documents

```javascript
db.students.countDocuments()
```

Condition ke saath:

```javascript
db.students.countDocuments({
    city: "Delhi"
})
```

---

# 36 — Update One

```javascript
db.students.updateOne(
    {
        name: "Nishar"
    },
    {
        $set: {
            age: 27
        }
    }
)
```

`$set` specific field update karta hai.

---

# 37 — Update Many

```javascript
db.students.updateMany(
    {
        city: "Delhi"
    },
    {
        $set: {
            country: "India"
        }
    }
)
```

Delhi ke matching documents update honge.

---

# 38 — `$inc`

Number ko increment karne ke liye:

```javascript
db.students.updateOne(
    {
        name: "Nishar"
    },
    {
        $inc: {
            age: 1
        }
    }
)
```

Age 1 se increase ho jayegi.

---

# 39 — `$unset`

Field remove karne ke liye:

```javascript
db.students.updateOne(
    {
        name: "Nishar"
    },
    {
        $unset: {
            country: ""
        }
    }
)
```

`country` field remove ho jayegi.

---

# 40 — Replace One

Pure document ko replace karne ke liye:

```javascript
db.students.replaceOne(
    {
        name: "Nishar"
    },
    {
        name: "Nishar",
        age: 27,
        city: "Delhi"
    }
)
```

### Difference

`updateOne()` me specific fields update kar sakte ho.

`replaceOne()` me matching document ko new document se replace karte ho.

---

# 41 — Delete One

```javascript
db.students.deleteOne({
    name: "Nishar"
})
```

Matching ek document delete hoga.

---

# 42 — Delete Many

```javascript
db.students.deleteMany({
    city: "Delhi"
})
```

Delhi ke matching documents delete honge.

---

# 43 — Delete All Documents

```javascript
db.students.deleteMany({})
```

Collection ke **saare documents delete** ho jayenge.

> Collection khud delete nahi hoti.

---

# 44 — Drop Collection

Collection ko completely remove karne ke liye:

```javascript
db.students.drop()
```

Isse `students` collection delete ho jayegi.

---

# 45 — Drop Database

Current database delete karne ke liye:

```javascript
db.dropDatabase()
```

⚠️ Is command ko carefully use karna chahiye.

---

# 46 — MongoDB Data Types

MongoDB multiple data types support karta hai:

```text
String
Number
Boolean
Array
Object
ObjectId
Date
Null
```

Example:

```javascript
{
    name: "Nishar",
    age: 26,
    active: true,
    skills: ["JavaScript", "React"],
    address: {
        city: "Delhi",
        country: "India"
    },
    createdAt: new Date()
}
```

---

# 47 — Embedded Documents

MongoDB me object ke andar object store kar sakte hain.

```javascript
{
    name: "Nishar",
    address: {
        city: "Delhi",
        pincode: 110025
    }
}
```

Isse **embedded document** kehte hain.

---

# 48 — Arrays

Array bhi store kar sakte hain:

```javascript
{
    name: "Nishar",
    skills: [
        "JavaScript",
        "React",
        "Node.js",
        "MongoDB"
    ]
}
```

---

# 49 — Nested Field Query

Nested field search:

```javascript
db.students.find({
    "address.city": "Delhi"
})
```

Dot notation ka use hua:

```text
address.city
```

---

# 50 — Array Query

Agar student ke skills me React hai:

```javascript
db.students.find({
    skills: "React"
})
```

---

# 51 — `$push`

Array me new item add karne ke liye:

```javascript
db.students.updateOne(
    {
        name: "Nishar"
    },
    {
        $push: {
            skills: "MongoDB"
        }
    }
)
```

---

# 52 — `$pull`

Array se item remove karne ke liye:

```javascript
db.students.updateOne(
    {
        name: "Nishar"
    },
    {
        $pull: {
            skills: "MongoDB"
        }
    }
)
```

---

# 53 — MongoDB Index

Index queries ko fast karne me help karta hai.

Example:

```javascript
db.students.createIndex({
    email: 1
})
```

Email field par index create hoga.

---

# 54 — List Indexes

```javascript
db.students.getIndexes()
```

Collection ke indexes show karega.

---

# 55 — Unique Index

Duplicate email prevent karne ke liye:

```javascript
db.students.createIndex(
    {
        email: 1
    },
    {
        unique: true
    }
)
```

---

# 56 — Aggregation

Aggregation MongoDB ka powerful feature hai jiska use data ko:

* Filter
* Group
* Calculate
* Transform
* Sort
* Analyze

karne ke liye hota hai.

Basic syntax:

```javascript
db.students.aggregate([
    {
        $group: {
            _id: "$city",
            total: {
                $sum: 1
            }
        }
    }
])
```

Ye city-wise students count kar sakta hai.

---

# 57 — `$match`

Aggregation me filtering:

```javascript
db.students.aggregate([
    {
        $match: {
            age: {
                $gte: 20
            }
        }
    }
])
```

---

# 58 — `$group`

Example:

```javascript
db.students.aggregate([
    {
        $group: {
            _id: "$city",
            count: {
                $sum: 1
            }
        }
    }
])
```

City ke according documents group honge.

---

# 59 — `$sum`

Total calculate karne ke liye:

```javascript
{
    $sum: "$salary"
}
```

Count ke liye:

```javascript
{
    $sum: 1
}
```

---

# 60 — `$avg`

Average calculate karne ke liye:

```javascript
{
    $avg: "$salary"
}
```

---

# 61 — `$max` and `$min`

Maximum:

```javascript
{
    $max: "$salary"
}
```

Minimum:

```javascript
{
    $min: "$salary"
}
```

---

# 62 — `$sort` in Aggregation

```javascript
db.students.aggregate([
    {
        $sort: {
            age: -1
        }
    }
])
```

---

# 63 — `$project`

Aggregation me output fields choose/transform karne ke liye:

```javascript
db.students.aggregate([
    {
        $project: {
            name: 1,
            age: 1
        }
    }
])
```

---

# 64 — `$limit`

```javascript
db.students.aggregate([
    {
        $limit: 5
    }
])
```

---

# 65 — Aggregation Pipeline

Aggregation stages pipeline me sequentially execute hote hain:

```text
Documents
   ↓
$match
   ↓
$group
   ↓
$sort
   ↓
$project
   ↓
Result
```

Example:

```javascript
db.students.aggregate([
    {
        $match: {
            age: {
                $gte: 20
            }
        }
    },
    {
        $group: {
            _id: "$city",
            count: {
                $sum: 1
            }
        }
    },
    {
        $sort: {
            count: -1
        }
    }
])
```

---

# 66 — MongoDB Relationships

MongoDB me related data represent karne ke common approaches:

### 1. Embedding

```javascript
{
    name: "Nishar",
    address: {
        city: "Delhi"
    }
}
```

### 2. Referencing

```javascript
{
    userId: ObjectId("...")
}
```

Choice data size, access pattern aur relationship par depend karti hai.

---

# 67 — MongoDB vs SQL

| SQL                   | MongoDB                  |
| --------------------- | ------------------------ |
| MySQL/PostgreSQL      | MongoDB                  |
| Table                 | Collection               |
| Row                   | Document                 |
| Column                | Field                    |
| Primary Key           | `_id`                    |
| JOIN                  | `$lookup`                |
| SQL Query             | MongoDB Query            |
| Fixed schema commonly | Flexible document schema |

---

# 68 — MongoDB + Node.js

Node.js application se MongoDB connect karne ke liye commonly:

```text
Node.js
   ↓
Mongoose
   ↓
MongoDB
```

Mongoose install:

```bash
npm install mongoose
```

---

# 69 — Mongoose Connection

```javascript
const mongoose = require("mongoose");

mongoose
    .connect(process.env.MONGO_URI)
    .then(() => {
        console.log(
            "MongoDB connected"
        );
    })
    .catch((error) => {
        console.log(error);
    });
```

---

# 70 — Mongoose kya hai?

**Mongoose** Node.js ke liye MongoDB object modeling library hai.

Ye help karta hai:

* Schema define karne me
* Models banane me
* Validation
* MongoDB operations
* Middleware/hooks
* Query building

etc. me.

---

# 71 — Mongoose Schema

Schema document ka expected structure define karta hai.

```javascript
const mongoose = require("mongoose");

const userSchema =
    new mongoose.Schema({

        name: {
            type: String,
            required: true
        },

        age: {
            type: Number
        },

        email: {
            type: String,
            required: true
        }

    });
```

---

# 72 — Mongoose Model

Schema se model create karte hain:

```javascript
const User =
    mongoose.model(
        "User",
        userSchema
    );
```

Ab `User` model se database operations kar sakte ho.

---

# 73 — Create Document with Mongoose

```javascript
const user =
    await User.create({
        name: "Nishar",
        age: 26,
        email: "nishar@example.com"
    });
```

---

# 74 — Find with Mongoose

All users:

```javascript
const users =
    await User.find();
```

One user:

```javascript
const user =
    await User.findOne({
        email: "nishar@example.com"
    });
```

By ID:

```javascript
const user =
    await User.findById(id);
```

---

# 75 — Update with Mongoose

```javascript
await User.findByIdAndUpdate(
    id,
    {
        age: 27
    },
    {
        new: true
    }
);
```

`new: true` updated document return karne ke liye commonly use hota hai.

---

# 76 — Delete with Mongoose

```javascript
await User.findByIdAndDelete(id);
```

---

# 77 — Validation

Schema me validation define kar sakte hain:

```javascript
const userSchema =
    new mongoose.Schema({

        name: {
            type: String,
            required: true
        },

        age: {
            type: Number,
            min: 18
        },

        email: {
            type: String,
            required: true,
            unique: true
        }

    });
```

---

# 78 — MongoDB + Express + Mongoose Flow

MERN backend ka important flow:

```text
React
  ↓
HTTP Request
  ↓
Express Route
  ↓
Controller
  ↓
Mongoose Model
  ↓
MongoDB
  ↓
Mongoose
  ↓
Controller
  ↓
JSON Response
  ↓
React
```

---

# 79 — Example MERN User API

### Route

```javascript
router.post(
    "/users",
    createUser
);
```

### Controller

```javascript
const createUser = async (
    req,
    res
) => {

    try {

        const user =
            await User.create(
                req.body
            );

        res.status(201).json(
            user
        );

    } catch (error) {

        res.status(500).json({
            message:
                "Server error"
        });

    }

};
```

---

# 80 — MongoDB Important Operators

```text
$gt
$gte
$lt
$lte
$eq
$ne
$in
$nin

$and
$or
$not
$nor

$set
$inc
$unset

$push
$pull

$match
$group
$sum
$avg
$max
$min
$sort
$project
$limit
```

---

# 81 — MongoDB Important Commands

```text
show dbs
use databaseName
db
show collections

db.createCollection()

insertOne()
insertMany()

find()
findOne()

updateOne()
updateMany()
replaceOne()

deleteOne()
deleteMany()

countDocuments()

sort()
limit()
skip()

createIndex()
getIndexes()

aggregate()

drop()
dropDatabase()
```

---

# 82 — Common Mistakes

### 1. Collection aur Database ko confuse karna

```text
Database
   ↓
Collection
   ↓
Document
```

### 2. `_id` ko ignore karna

MongoDB documents me `_id` important unique identifier hota hai.

### 3. `updateOne()` me `$set` bhool jana

Specific field update karne ke liye commonly:

```javascript
{
    $set: {
        age: 27
    }
}
```

use karte hain.

### 4. `deleteMany({})` carefully use karna

```javascript
db.students.deleteMany({})
```

**saare documents delete** kar dega.

### 5. Database aur collection automatically samajhna

MongoDB me database/collection persistence data creation ke context me samajhna important hai.

---

# 83 — Interview Questions

### Q1. MongoDB kya hai?

**Answer:**
MongoDB ek NoSQL, document-oriented database hai jo data ko BSON documents ke form me store karta hai.

### Q2. MongoDB aur MySQL me difference?

**Answer:**
MySQL relational database hai jo tables/rows/columns use karta hai, jabki MongoDB document-oriented NoSQL database hai jo collections aur documents use karta hai.

### Q3. Collection kya hai?

**Answer:**
Collection MongoDB me documents ka group hota hai aur conceptually SQL table ke similar hai.

### Q4. Document kya hai?

**Answer:**
MongoDB me individual record ko document kehte hain.

### Q5. `_id` kya hai?

**Answer:**
`_id` document ka unique identifier hota hai. Agar manually provide nahi kiya jaye to MongoDB generally ObjectId generate karta hai.

### Q6. BSON kya hai?

**Answer:**
BSON ka full form **Binary JSON** hai. MongoDB internally documents ko BSON format me store karta hai.

### Q7. `find()` aur `findOne()` me difference?

**Answer:**

```text
find()
→ Matching documents ka cursor/result set

findOne()
→ Ek matching document
```

### Q8. `$set` kya karta hai?

**Answer:**
Document ke specific field ki value set/update karta hai.

### Q9. `$inc` kya karta hai?

**Answer:**
Numeric value ko increment/decrement karne ke liye use hota hai.

### Q10. `$push` kya karta hai?

**Answer:**
Array me new element add karta hai.

### Q11. `$pull` kya karta hai?

**Answer:**
Array se matching element remove karta hai.

### Q12. Aggregation kya hai?

**Answer:**
Aggregation MongoDB me data ko filter, group, calculate aur transform karke analytical results generate karne ka framework hai.

### Q13. Index kya hai?

**Answer:**
Index query performance improve karne ke liye data structure provide karta hai, lekin indexes additional storage aur write overhead bhi introduce karte hain.

### Q14. Mongoose kya hai?

**Answer:**
Mongoose Node.js ke liye MongoDB object modeling library hai jo schemas, models, validation aur database operations ko easier banati hai.

### Q15. MongoDB me JOIN hota hai?

**Answer:**
MongoDB relational SQL JOIN ke bajay `$lookup` aggregation stage provide karta hai. Saath hi embedding aur referencing bhi relationships represent karne ke approaches hain.

---

# 84 — Practice Questions

## Beginner

### Q1

`students` collection create karo.

### Q2

5 students insert karo.

### Q3

Saare students find karo.

### Q4

Sirf Delhi ke students find karo.

### Q5

Age 20 se greater students find karo.

### Q6

Age 18 se less ya equal students find karo.

---

## Intermediate

### Q7

Delhi ke students ki age 1 year increase karo.

### Q8

Sabhi students me `country: "India"` add karo.

### Q9

Kisi ek student ko delete karo.

### Q10

Age ke basis par descending order me students show karo.

### Q11

Sirf first 3 students show karo.

### Q12

City-wise students ka count aggregation se nikalo.

---

## Advanced

### Q13

Average age city-wise calculate karo.

### Q14

Students ko age ke according group karo.

### Q15

Email par unique index create karo.

### Q16

Nested `address.city` ke basis par students search karo.

### Q17

Skills array me `"MongoDB"` add karo.

### Q18

Skills array se `"JavaScript"` remove karo.

---

# 85 — Quick Revision

```text
MongoDB
   ↓
NoSQL Database
   ↓
Database
   ↓
Collection
   ↓
Document
   ↓
Fields
```

### CRUD

```text
Create → insertOne()
Read   → find()
Update → updateOne()
Delete → deleteOne()
```

### Query

```text
$gt
$gte
$lt
$lte
$in
$nin
$and
$or
```

### Update

```text
$set
$inc
$unset
$push
$pull
```

### Aggregation

```text
$match
$group
$sum
$avg
$max
$min
$sort
$project
$limit
```

### MERN

```text
MongoDB
   ↓
Express.js
   ↓
React.js
   ↓
Node.js
```

---

# 86 — MongoDB Interview ke liye Most Important Topics

```text
1. MongoDB kya hai?
2. SQL vs MongoDB
3. Database / Collection / Document
4. BSON
5. ObjectId
6. CRUD Operations
7. Query Operators
8. Logical Operators
9. Projection
10. Sorting
11. Pagination
12. Update Operators
13. Arrays
14. Embedded Documents
15. Indexes
16. Aggregation
17. $match
18. $group
19. $lookup
20. Embedding vs Referencing
21. MongoDB Atlas
22. Mongoose
23. Schema
24. Model
25. Validation
26. MongoDB + Express
27. MongoDB + React
28. Complete MERN CRUD API
```

---

# 87 — Complete MERN Learning Flow

```text
JavaScript
    ↓
Node.js
    ↓
Express.js
    ↓
MongoDB
    ↓
Mongoose
    ↓
REST API
    ↓
CRUD
    ↓
Authentication
    ↓
React
    ↓
MERN Full Stack
```

**Ye MongoDB documentation `.md` file me directly paste kar sakte ho.**
