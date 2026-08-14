
````markdown
# HTML — Complete Documentation

HTML (HyperText Markup Language) web pages ka structure banane ke liye use hoti hai.

HTML programming language nahi, balki **markup language** hai.

---

# 01 — Introduction to HTML

## What is HTML?

HTML ka full form **HyperText Markup Language** hai.

HTML ka use website/web page ka structure create karne ke liye hota hai.

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>

    <h1>Hello World</h1>
    <p>This is my first HTML page.</p>

</body>
</html>
````

### Explanation

* `<!DOCTYPE html>` → Browser ko batata hai ki document HTML5 hai.
* `<html>` → Pura HTML document.
* `<head>` → Page ki information/metadata.
* `<title>` → Browser tab ka title.
* `<body>` → User ko page par jo content dikhega.
* `<h1>` → Main heading.
* `<p>` → Paragraph.

---

# 02 — Basic HTML Structure

HTML document ka basic structure:

```html
<!DOCTYPE html>

<html>

<head>
    <title>Page Title</title>
</head>

<body>

    <h1>Hello World</h1>

</body>

</html>
```

### Important

HTML me generally elements opening aur closing tag ke saath likhe jaate hain:

```html
<p>Hello</p>
```

Yahan:

* `<p>` → Opening tag
* `Hello` → Content
* `</p>` → Closing tag

---

# 03 — HTML Tags

HTML tags browser ko batate hain ki content ko kaise treat karna hai.

Example:

```html
<h1>Heading</h1>
<p>Paragraph</p>
```

Common tags:

| Tag        | Use                    |
| ---------- | ---------------------- |
| `<h1>`     | Main heading           |
| `<h2>`     | Sub-heading            |
| `<p>`      | Paragraph              |
| `<br>`     | Line break             |
| `<hr>`     | Horizontal line        |
| `<strong>` | Important/bold text    |
| `<em>`     | Emphasized/italic text |
| `<mark>`   | Highlighted text       |

---

# 04 — Headings

HTML me 6 levels ki headings hoti hain:

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

### Explanation

`<h1>` sabse important/main heading hoti hai.

`<h6>` lowest-level heading hoti hai.

Usually page par main heading ke liye `<h1>` use karna chahiye.

---

# 05 — Paragraph

Paragraph ke liye `<p>` use hota hai.

```html
<p>This is a paragraph.</p>
```

Multiple paragraphs:

```html
<p>This is first paragraph.</p>

<p>This is second paragraph.</p>
```

---

# 06 — Line Break

Line break ke liye `<br>` use hota hai.

```html
<p>Hello<br>World</p>
```

Output:

```text
Hello
World
```

`<br>` ek void/self-closing type element hai, iska closing tag nahi hota.

---

# 07 — Horizontal Line

Horizontal line ke liye:

```html
<hr>
```

Example:

```html
<h1>HTML</h1>

<hr>

<p>HTML documentation</p>
```

---

# 08 — Text Formatting

## Bold

```html
<strong>Important Text</strong>
```

Ya:

```html
<b>Bold Text</b>
```

`<strong>` semantic meaning bhi provide karta hai, isliye important content ke liye prefer kiya jata hai.

## Italic / Emphasis

```html
<em>Important Text</em>
```

Ya:

```html
<i>Italic Text</i>
```

## Highlight

```html
<mark>Highlighted Text</mark>
```

## Small Text

```html
<small>Small Text</small>
```

## Deleted Text

```html
<del>Old Price</del>
```

## Inserted Text

```html
<ins>New Text</ins>
```

---

# 09 — Links

Link create karne ke liye `<a>` tag use hota hai.

```html
<a href="https://www.google.com">Google</a>
```

### `href`

`href` attribute link ka destination define karta hai.

## Open Link in New Tab

```html
<a href="https://www.google.com" target="_blank">
    Google
</a>
```

---

# 10 — Images

Image add karne ke liye `<img>` use hota hai.

```html
<img src="image.jpg" alt="My Image">
```

### Important Attributes

* `src` → Image ka path
* `alt` → Image ka alternative text

Example:

```html
<img 
    src="profile.jpg" 
    alt="Profile Picture"
    width="200"
>
```

`<img>` ka closing tag nahi hota.

---

# 11 — Lists

## Unordered List

Bullets ke liye `<ul>`:

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

## Ordered List

Numbered list ke liye `<ol>`:

```html
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

## Nested List

```html
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>
</ul>
```

---

# 12 — Tables

Table create karne ke liye:

* `<table>` → Table
* `<tr>` → Table row
* `<th>` → Header cell
* `<td>` → Data cell

Example:

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>

    <tr>
        <td>Ali</td>
        <td>25</td>
    </tr>

    <tr>
        <td>Rahul</td>
        <td>24</td>
    </tr>
</table>
```

---

# 13 — Table Sections

Large tables me semantic structure ke liye:

```html
<table>

    <thead>
        <tr>
            <th>Name</th>
            <th>Salary</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Ali</td>
            <td>50000</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total</td>
            <td>50000</td>
        </tr>
    </tfoot>

</table>
```

---

# 14 — HTML Attributes

Attributes elements ko additional information provide karte hain.

Example:

```html
<a href="https://google.com">Google</a>
```

Yahan:

```text
href = attribute
```

Another example:

```html
<img src="photo.jpg" alt="Profile">
```

Yahan:

```text
src = attribute
alt = attribute
```

Common attributes:

| Attribute | Use                   |
| --------- | --------------------- |
| `id`      | Unique identification |
| `class`   | Group/style elements  |
| `style`   | Inline CSS            |
| `title`   | Tooltip information   |
| `href`    | Link destination      |
| `src`     | Resource/image path   |
| `alt`     | Alternative text      |
| `target`  | Link opening behavior |

---

# 15 — ID and Class

## ID

`id` kisi element ko unique identity dene ke liye use hota hai.

```html
<h1 id="main-heading">Hello</h1>
```

Ek page par same ID ko multiple elements ko nahi dena chahiye.

## Class

`class` multiple elements par apply ki ja sakti hai.

```html
<p class="text">Hello</p>
<p class="text">World</p>
```

CSS me:

```css
.text {
    color: blue;
}
```

---

# 16 — Div

`<div>` ek generic block-level container hai.

```html
<div>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</div>
```

`div` ka use elements ko group karne ke liye bahut common hai.

---

# 17 — Span

`<span>` inline container hai.

```html
<p>
    My name is <span>Nishar</span>.
</p>
```

Mostly kisi specific text ko style ya target karne ke liye use hota hai.

---

# 18 — Block vs Inline Elements

## Block Elements

Normally new line se start hote hain.

Examples:

```text
<div>
<p>
<h1>
<section>
<header>
<footer>
```

## Inline Elements

Same line me content ke saath appear hote hain.

Examples:

```text
<span>
<a>
<strong>
<em>
<img>
```

---

# 19 — Semantic HTML

Semantic tags element ke purpose ko clearly describe karte hain.

Important semantic elements:

```html
<header></header>

<nav></nav>

<main></main>

<section></section>

<article></article>

<aside></aside>

<footer></footer>
```

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
</nav>

<main>

    <section>
        <h2>About Me</h2>
        <p>This is my portfolio.</p>
    </section>

</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

### Semantic HTML ke benefits

* Code readable hota hai
* SEO improve ho sakta hai
* Accessibility better hoti hai
* Browser aur search engines ko structure samajhne me help milti hai

---

# 20 — Forms

User se data lene ke liye forms use hote hain.

```html
<form>

    <label>Name:</label>
    <input type="text">

    <br><br>

    <label>Email:</label>
    <input type="email">

    <br><br>

    <button type="submit">Submit</button>

</form>
```

---

# 21 — Input Types

HTML me different input types hote hain.

```html
<input type="text">

<input type="email">

<input type="password">

<input type="number">

<input type="date">

<input type="file">

<input type="checkbox">

<input type="radio">

<input type="submit">

<input type="search">

<input type="tel">

<input type="url">
```

---

# 22 — Label

Input ko describe karne ke liye `<label>` use hota hai.

```html
<label for="email">Email:</label>

<input 
    type="email" 
    id="email"
>
```

`for` attribute input ke `id` se match karta hai.

---

# 23 — Select Dropdown

Dropdown banane ke liye:

```html
<label for="city">City:</label>

<select id="city">

    <option>Delhi</option>
    <option>Mumbai</option>
    <option>Patna</option>

</select>
```

---

# 24 — Textarea

Multiple lines ka text lene ke liye:

```html
<textarea 
    rows="5" 
    cols="30"
></textarea>
```

Example:

```html
<label for="message">Message:</label>

<textarea 
    id="message"
    placeholder="Enter your message"
></textarea>
```

---

# 25 — Button

Button ke liye:

```html
<button>Click Me</button>
```

Form me:

```html
<button type="submit">Submit</button>
```

Types:

```html
<button type="submit">Submit</button>

<button type="reset">Reset</button>

<button type="button">Click</button>
```

---

# 26 — Audio

Audio add karne ke liye:

```html
<audio controls>
    <source src="song.mp3" type="audio/mpeg">
</audio>
```

`controls` user ko play/pause controls provide karta hai.

---

# 27 — Video

Video add karne ke liye:

```html
<video width="500" controls>

    <source src="video.mp4" type="video/mp4">

</video>
```

---

# 28 — iframe

Kisi external webpage/video ko embed karne ke liye:

```html
<iframe
    src="https://www.example.com"
    width="600"
    height="400">
</iframe>
```

YouTube videos ko bhi iframe ke through embed kiya ja sakta hai.

---

# 29 — HTML Comments

Comments browser me display nahi hote.

```html
<!-- This is a comment -->
```

Multiple lines:

```html
<!--
    This is
    a multiline
    comment
-->
```

Comments code ko explain/document karne ke liye useful hain.

---

# 30 — HTML Entities

Reserved characters ko display karne ke liye entities use hoti hain.

Examples:

```html
&lt;   <!-- < -->
&gt;   <!-- > -->
&amp;  <!-- & -->
&nbsp; <!-- Space -->
&quot; <!-- " -->
```

Example:

```html
<p>5 &lt; 10</p>
```

Output:

```text
5 < 10
```

---

# 31 — Meta Tags

`<head>` ke andar metadata provide karne ke liye meta tags use hote hain.

```html
<head>

    <meta charset="UTF-8">

    <meta 
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>My Website</title>

</head>
```

### Important

`charset="UTF-8"` different languages aur special characters ko properly support karta hai.

`viewport` responsive design ke liye important hai.

---

# 32 — Favicon

Browser tab me icon add karne ke liye:

```html
<link 
    rel="icon" 
    href="favicon.ico"
>
```

---

# 33 — CSS Connect Karna

External CSS file:

```html
<head>

    <link 
        rel="stylesheet" 
        href="style.css"
    >

</head>
```

CSS file:

```css
body {
    background-color: lightgray;
}
```

---

# 34 — JavaScript Connect Karna

External JavaScript:

```html
<script src="script.js"></script>
```

Usually `body` ke end me bhi add kiya ja sakta hai:

```html
<body>

    <h1>Hello</h1>

    <script src="script.js"></script>

</body>
```

---

# 35 — HTML File Structure

Typical basic project:

```text
my-website/
│
├── index.html
├── style.css
├── script.js
│
└── images/
    └── logo.png
```

`index.html` generally website ka main HTML page hota hai.

---

# 36 — Complete HTML Example

```html
<!DOCTYPE html>

<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta 
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>My Portfolio</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <header>

        <h1>Md Nishar</h1>

        <nav>

            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#skills">Skills</a>
            <a href="#contact">Contact</a>

        </nav>

    </header>

    <main>

        <section id="home">

            <h2>Welcome</h2>

            <p>
                Welcome to my portfolio website.
            </p>

        </section>

        <section id="about">

            <h2>About Me</h2>

            <p>
                I am learning web development.
            </p>

        </section>

        <section id="skills">

            <h2>Skills</h2>

            <ul>

                <li>HTML</li>
                <li>CSS</li>
                <li>JavaScript</li>
                <li>React</li>

            </ul>

        </section>

    </main>

    <footer>

        <p>Copyright 2026</p>

    </footer>

    <script src="script.js"></script>

</body>

</html>
```

---

# 37 — Important HTML Tags Cheat Sheet

| Tag               | Purpose                    |
| ----------------- | -------------------------- |
| `<!DOCTYPE html>` | HTML5 document declaration |
| `<html>`          | Root element               |
| `<head>`          | Metadata                   |
| `<title>`         | Browser tab title          |
| `<body>`          | Visible page content       |
| `<h1>`–`<h6>`     | Headings                   |
| `<p>`             | Paragraph                  |
| `<a>`             | Link                       |
| `<img>`           | Image                      |
| `<ul>`            | Unordered list             |
| `<ol>`            | Ordered list               |
| `<li>`            | List item                  |
| `<table>`         | Table                      |
| `<tr>`            | Table row                  |
| `<th>`            | Table header               |
| `<td>`            | Table data                 |
| `<form>`          | Form                       |
| `<input>`         | Input field                |
| `<textarea>`      | Multi-line input           |
| `<select>`        | Dropdown                   |
| `<option>`        | Dropdown option            |
| `<button>`        | Button                     |
| `<div>`           | Block container            |
| `<span>`          | Inline container           |
| `<header>`        | Header                     |
| `<nav>`           | Navigation                 |
| `<main>`          | Main content               |
| `<section>`       | Section                    |
| `<article>`       | Independent content        |
| `<aside>`         | Side content               |
| `<footer>`        | Footer                     |
| `<audio>`         | Audio                      |
| `<video>`         | Video                      |
| `<iframe>`        | Embedded content           |

---

# 38 — Important Attributes Cheat Sheet

| Attribute     | Purpose                        |
| ------------- | ------------------------------ |
| `id`          | Unique element identification  |
| `class`       | Group elements                 |
| `href`        | Link URL                       |
| `src`         | Resource/image path            |
| `alt`         | Alternative image text         |
| `title`       | Additional information/tooltip |
| `style`       | Inline CSS                     |
| `target`      | Link opening behavior          |
| `width`       | Width                          |
| `height`      | Height                         |
| `placeholder` | Input hint                     |
| `required`    | Makes input compulsory         |
| `disabled`    | Disables element               |
| `checked`     | Selects checkbox/radio         |
| `selected`    | Selects dropdown option        |
| `name`        | Form field name                |
| `value`       | Field value                    |

---

# 39 — HTML Best Practices

### 1. Semantic HTML use karo

Instead of:

```html
<div class="header">
```

Prefer:

```html
<header>
```

### 2. Images me `alt` do

```html
<img src="logo.png" alt="Company Logo">
```

### 3. Proper indentation rakho

Bad:

```html
<div><h1>Hello</h1><p>Welcome</p></div>
```

Better:

```html
<div>

    <h1>Hello</h1>

    <p>Welcome</p>

</div>
```

### 4. IDs unique rakho

```html
<h1 id="title">Hello</h1>
```

Same page par multiple elements ko same `id` nahi dena chahiye.

### 5. External CSS aur JavaScript use karo

Large project me inline CSS/JS avoid karna better hai.

---

# 40 — HTML Interview Questions

## Beginner

### Q1. What is HTML?

HTML stands for HyperText Markup Language and is used to structure web pages.

### Q2. Is HTML a programming language?

No. HTML is a markup language.

### Q3. What is HTML5?

HTML5 is the modern version of HTML that introduced many semantic elements and multimedia features.

### Q4. What is the purpose of `<!DOCTYPE html>`?

It tells the browser that the document uses HTML5.

### Q5. What is the difference between `<div>` and `<span>`?

`div` is generally a block-level container, while `span` is an inline container.

### Q6. What is an attribute?

An attribute provides additional information about an HTML element.

Example:

```html
<a href="https://google.com">Google</a>
```

Here `href` is an attribute.

### Q7. Difference between `id` and `class`?

`id` is intended to uniquely identify an element, while the same `class` can be used on multiple elements.

### Q8. What is semantic HTML?

Semantic HTML uses meaningful elements such as:

```html
<header>
<nav>
<main>
<section>
<article>
<footer>
```

to describe the purpose of content.

### Q9. What is the difference between `<strong>` and `<b>`?

`<b>` visually makes text bold, while `<strong>` also conveys that the content is important.

### Q10. What is the difference between `<em>` and `<i>`?

`<i>` represents text in an alternate voice/mood, while `<em>` conveys emphasis.

---

# 41 — Practice Questions

### Practice 1

Create a webpage containing:

* Your name
* Your education
* Your skills
* Your hobbies

---

### Practice 2

Create a student table containing:

* Name
* Roll Number
* Course
* Marks

---

### Practice 3

Create a registration form containing:

* Name
* Email
* Password
* Age
* Gender
* City
* Submit button

---

### Practice 4

Create a portfolio webpage using:

```text
<header>
<nav>
<main>
<section>
<article>
<footer>
```

---

### Practice 5

Create a product page containing:

* Product image
* Product name
* Price
* Description
* Features list
* Buy button

---

# 42 — Interview Preparation Checklist

Before moving to CSS, make sure you understand:

* [ ] HTML document structure
* [ ] HTML tags
* [ ] Headings
* [ ] Paragraphs
* [ ] Links
* [ ] Images
* [ ] Lists
* [ ] Tables
* [ ] Forms
* [ ] Input types
* [ ] Attributes
* [ ] ID vs class
* [ ] Block vs inline
* [ ] Semantic HTML
* [ ] Div and span
* [ ] Audio/video
* [ ] iframe
* [ ] Meta tags
* [ ] Favicon
* [ ] HTML entities
* [ ] Connecting CSS
* [ ] Connecting JavaScript

```

**Isko `README.md` naam se save kar dena.** Ye tumhare MERN documentation folder me `HTML/README.md` ke liye suitable hai.
```
