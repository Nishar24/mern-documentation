Bilkul bhai. **CSS ka bhi HTML wale format me complete `README.md` documentation** bana raha hoon — code + Hinglish explanation + examples + interview questions + practice. Isko apne MERN documentation me `CSS/README.md` me rakh sakte ho.

````markdown
# CSS — Complete Documentation

CSS ka full form **Cascading Style Sheets** hai.

CSS ka use HTML elements ko **style, design aur layout** dene ke liye hota hai.

HTML → Structure  
CSS → Design / Styling  
JavaScript → Logic / Interactivity

---

# 01 — Introduction to CSS

## What is CSS?

CSS ek stylesheet language hai jo HTML elements ki appearance aur layout control karti hai.

CSS se hum:

- Colors
- Fonts
- Size
- Spacing
- Borders
- Background
- Layout
- Responsive design
- Animations
- Transitions

etc. control kar sakte hain.

Example:

```html
<h1>Hello World</h1>
````

CSS:

```css
h1 {
    color: blue;
    font-size: 40px;
}
```

Yahan:

```text
color → Text ka color
font-size → Text ka size
```

---

# 02 — CSS Syntax

Basic CSS syntax:

```css
selector {
    property: value;
}
```

Example:

```css
h1 {
    color: red;
    font-size: 30px;
}
```

### Explanation

```text
h1          → Selector
color       → Property
red         → Value
font-size   → Property
30px        → Value
```

---

# 03 — CSS Add Karne ke Methods

CSS ko HTML me 3 tarike se add kar sakte hain:

1. Inline CSS
2. Internal CSS
3. External CSS

---

# 04 — Inline CSS

CSS directly HTML element ke andar `style` attribute se likhte hain.

```html
<h1 style="color: red;">
    Hello World
</h1>
```

### Advantages

* Quick testing ke liye useful

### Disadvantages

* Code difficult to maintain hota hai
* Reusability kam hoti hai
* Large projects ke liye recommended nahi

---

# 05 — Internal CSS

HTML ke `<head>` ke andar `<style>` tag me CSS likhte hain.

```html
<!DOCTYPE html>

<html>

<head>

    <style>

        h1 {
            color: blue;
        }

        p {
            font-size: 20px;
        }

    </style>

</head>

<body>

    <h1>Hello World</h1>

    <p>Welcome to my website.</p>

</body>

</html>
```

---

# 06 — External CSS

CSS ko separate `.css` file me likhna.

HTML:

```html
<link rel="stylesheet" href="style.css">
```

CSS:

```css
h1 {
    color: blue;
}
```

### Recommended

Real projects me **External CSS** commonly preferred hota hai because:

* Reusable
* Maintainable
* Clean code
* Multiple HTML pages me use kar sakte hain

---

# 07 — CSS Selectors

Selectors HTML elements ko target karte hain.

Common selectors:

* Element selector
* ID selector
* Class selector
* Universal selector
* Group selector
* Attribute selector
* Descendant selector
* Child selector

---

# 08 — Element Selector

HTML:

```html
<h1>Hello</h1>
<p>Welcome</p>
```

CSS:

```css
h1 {
    color: red;
}

p {
    color: blue;
}
```

Element selector directly tag ko target karta hai.

---

# 09 — Class Selector

HTML:

```html
<p class="text">Hello</p>
<p class="text">World</p>
```

CSS:

```css
.text {
    color: green;
}
```

Class selector ke liye `.` use hota hai.

```css
.class-name {
}
```

Ek class ko multiple elements par use kar sakte hain.

---

# 10 — ID Selector

HTML:

```html
<h1 id="title">Hello World</h1>
```

CSS:

```css
#title {
    color: red;
}
```

ID selector ke liye `#` use hota hai.

```css
#id-name {
}
```

ID generally unique hona chahiye.

---

# 11 — Universal Selector

Sabhi elements ko select karne ke liye:

```css
* {
    margin: 0;
    padding: 0;
}
```

---

# 12 — Group Selector

Multiple selectors ko ek saath style karna:

```css
h1,
h2,
p {
    color: blue;
}
```

Isse teeno elements par same color apply hoga.

---

# 13 — Attribute Selector

Specific attribute wale elements ko select kar sakte hain.

```css
input[type="text"] {
    border: 1px solid black;
}
```

Example:

```html
<input type="text">

<input type="email">
```

CSS sirf text input par apply hoga.

---

# 14 — Descendant Selector

Parent ke andar kisi element ko target karna:

```css
div p {
    color: red;
}
```

Matlab:

```text
div ke andar ke sabhi p
```

---

# 15 — Child Selector

Direct child ko target karna:

```css
div > p {
    color: blue;
}
```

`>` ka matlab direct child.

---

# 16 — Colors

CSS me colors different ways se define kar sakte hain.

## Color Name

```css
h1 {
    color: red;
}
```

## HEX

```css
h1 {
    color: #ff0000;
}
```

## RGB

```css
h1 {
    color: rgb(255, 0, 0);
}
```

## RGBA

```css
h1 {
    color: rgba(255, 0, 0, 0.5);
}
```

## HSL

```css
h1 {
    color: hsl(0, 100%, 50%);
}
```

---

# 17 — Background

Background color:

```css
body {
    background-color: lightgray;
}
```

Background image:

```css
body {
    background-image: url("background.jpg");
}
```

Background repeat:

```css
body {
    background-repeat: no-repeat;
}
```

Background size:

```css
body {
    background-size: cover;
}
```

Background position:

```css
body {
    background-position: center;
}
```

---

# 18 — Text Properties

## Text Color

```css
p {
    color: blue;
}
```

## Text Alignment

```css
p {
    text-align: center;
}
```

Values:

```text
left
center
right
justify
```

## Text Decoration

```css
a {
    text-decoration: none;
}
```

Other values:

```text
underline
overline
line-through
none
```

## Text Transform

```css
p {
    text-transform: uppercase;
}
```

Values:

```text
uppercase
lowercase
capitalize
```

## Letter Spacing

```css
h1 {
    letter-spacing: 2px;
}
```

## Word Spacing

```css
p {
    word-spacing: 5px;
}
```

## Line Height

```css
p {
    line-height: 1.6;
}
```

---

# 19 — Font Properties

## Font Family

```css
body {
    font-family: Arial, sans-serif;
}
```

## Font Size

```css
h1 {
    font-size: 40px;
}
```

## Font Weight

```css
p {
    font-weight: bold;
}
```

Common values:

```text
normal
bold
100
200
300
400
500
600
700
800
900
```

## Font Style

```css
p {
    font-style: italic;
}
```

---

# 20 — CSS Units

CSS me different units use hote hain.

## Absolute Units

```text
px
```

Example:

```css
h1 {
    font-size: 30px;
}
```

## Relative Units

```text
%
em
rem
vw
vh
```

---

# 21 — Percentage

```css
.container {
    width: 50%;
}
```

Parent ke according size calculate hota hai.

---

# 22 — em

`em` generally current/parent font size ke relative hota hai.

```css
.parent {
    font-size: 20px;
}

.child {
    font-size: 2em;
}
```

Child ka size approximately:

```text
2 × 20px = 40px
```

---

# 23 — rem

`rem` root element (`html`) ke font size ke relative hota hai.

```css
html {
    font-size: 16px;
}

h1 {
    font-size: 2rem;
}
```

Result:

```text
2 × 16px = 32px
```

---

# 24 — Viewport Units

## vw

Viewport width ka percentage.

```css
.container {
    width: 50vw;
}
```

## vh

Viewport height ka percentage.

```css
.container {
    height: 100vh;
}
```

---

# 25 — Width and Height

```css
.box {
    width: 300px;
    height: 200px;
}
```

Maximum width:

```css
.container {
    max-width: 1200px;
}
```

Minimum width:

```css
.container {
    min-width: 300px;
}
```

---

# 26 — CSS Box Model

CSS Box Model bahut important concept hai.

Har HTML element ko approximately ek box ki tarah samjha ja sakta hai.

Structure:

```text
+---------------------------+
|          Margin           |
|  +---------------------+  |
|  |       Border        |  |
|  | +-----------------+ |  |
|  | |     Padding     | |  |
|  | | +-------------+ | |  |
|  | | |   Content   | | |  |
|  | | +-------------+ | |  |
|  | +-----------------+ |  |
|  +---------------------+  |
+---------------------------+
```

Four main parts:

```text
Content
Padding
Border
Margin
```

---

# 27 — Padding

Element ke content aur border ke beech ka space.

```css
.box {
    padding: 20px;
}
```

Individual:

```css
.box {
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 30px;
    padding-left: 40px;
}
```

Short-hand:

```css
.box {
    padding: 10px 20px 30px 40px;
}
```

Order:

```text
Top
Right
Bottom
Left
```

---

# 28 — Margin

Elements ke bahar ka space.

```css
.box {
    margin: 20px;
}
```

Centering:

```css
.box {
    width: 500px;
    margin: 0 auto;
}
```

---

# 29 — Border

```css
.box {
    border: 1px solid black;
}
```

Individual:

```css
.box {
    border-width: 2px;
    border-style: solid;
    border-color: red;
}
```

Border radius:

```css
.box {
    border-radius: 10px;
}
```

Circle:

```css
.profile {
    border-radius: 50%;
}
```

---

# 30 — box-sizing

Default box model me padding aur border element ke final dimensions ko affect kar sakte hain.

Common practice:

```css
* {
    box-sizing: border-box;
}
```

`border-box` me declared width/height ke andar padding aur border include ho jate hain.

---

# 31 — Display Property

Important display values:

```text
block
inline
inline-block
none
flex
grid
```

---

# 32 — Display Block

```css
div {
    display: block;
}
```

Block element generally new line se start hota hai.

---

# 33 — Display Inline

```css
span {
    display: inline;
}
```

Inline elements same line me aa sakte hain.

---

# 34 — Inline-block

```css
.box {
    display: inline-block;
    width: 200px;
    height: 100px;
}
```

Inline-block se same line me rehkar width/height control kar sakte hain.

---

# 35 — Display None

Element ko hide karne ke liye:

```css
.box {
    display: none;
}
```

Element layout se bhi remove ho jata hai.

---

# 36 — Position Property

Important position values:

```text
static
relative
absolute
fixed
sticky
```

---

# 37 — Position Static

Default position:

```css
.box {
    position: static;
}
```

---

# 38 — Position Relative

Element ki current position ko reference bana sakte hain.

```css
.box {
    position: relative;
    top: 20px;
    left: 30px;
}
```

---

# 39 — Position Absolute

Element nearest positioned ancestor ke according position hota hai.

```css
.parent {
    position: relative;
}

.child {
    position: absolute;
    top: 0;
    right: 0;
}
```

Ye pattern cards, badges, icons etc. me commonly use hota hai.

---

# 40 — Position Fixed

Viewport ke according fixed rehta hai.

```css
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
}
```

Scroll karne par bhi position fixed reh sakti hai.

---

# 41 — Position Sticky

Element scrolling ke time ek position par stick ho sakta hai.

```css
.navbar {
    position: sticky;
    top: 0;
}
```

---

# 42 — z-index

Overlapping elements ka stacking order control karta hai.

```css
.modal {
    position: fixed;
    z-index: 1000;
}
```

Higher `z-index` generally higher stacking order deta hai when the relevant stacking context/positioning conditions apply.

---

# 43 — Flexbox

Flexbox one-dimensional layout system hai.

Container:

```css
.container {
    display: flex;
}
```

HTML:

```html
<div class="container">

    <div>Box 1</div>
    <div>Box 2</div>
    <div>Box 3</div>

</div>
```

---

# 44 — flex-direction

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Values:

```text
row
row-reverse
column
column-reverse
```

---

# 45 — justify-content

Main axis par alignment.

```css
.container {
    display: flex;
    justify-content: center;
}
```

Common values:

```text
flex-start
center
flex-end
space-between
space-around
space-evenly
```

---

# 46 — align-items

Cross axis par alignment.

```css
.container {
    display: flex;
    align-items: center;
}
```

---

# 47 — gap

Flex/grid items ke beech space:

```css
.container {
    display: flex;
    gap: 20px;
}
```

---

# 48 — Flex Wrap

Items ko next line me wrap karne ke liye:

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

---

# 49 — Common Flexbox Centering

Horizontal + vertical center:

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

Agar full screen center chahiye:

```css
.container {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
}
```

---

# 50 — CSS Grid

Grid two-dimensional layout system hai.

```css
.container {
    display: grid;
}
```

Columns:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

Isse 3 equal columns banenge.

---

# 51 — Grid Gap

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

---

# 52 — repeat()

```css
grid-template-columns: repeat(3, 1fr);
```

Matlab:

```text
1fr 1fr 1fr
```

---

# 53 — CSS Grid Example

HTML:

```html
<div class="grid">

    <div>1</div>
    <div>2</div>
    <div>3</div>
    <div>4</div>

</div>
```

CSS:

```css
.grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}
```

---

# 54 — Flexbox vs Grid

## Flexbox

One-dimensional layout:

```text
Row OR Column
```

Best for:

* Navbar
* Buttons
* Small components
* Aligning items

## Grid

Two-dimensional layout:

```text
Rows + Columns
```

Best for:

* Dashboard
* Gallery
* Card layouts
* Complex page layouts

---

# 55 — Pseudo-classes

Element ki special state ko target karte hain.

## Hover

```css
button:hover {
    background-color: blue;
}
```

Mouse button ke upar aane par style change hoga.

## Focus

```css
input:focus {
    border-color: blue;
}
```

## First Child

```css
li:first-child {
    color: red;
}
```

## Last Child

```css
li:last-child {
    color: blue;
}
```

---

# 56 — Pseudo-elements

Element ke specific part ko style karne ke liye.

## ::before

```css
h1::before {
    content: "★ ";
}
```

## ::after

```css
h1::after {
    content: " ✓";
}
```

Other:

```text
::first-letter
::first-line
::selection
```

---

# 57 — CSS Transitions

Property changes ko smooth banane ke liye:

```css
button {
    background-color: blue;
    transition: 0.3s;
}

button:hover {
    background-color: red;
}
```

Better:

```css
button {
    transition: background-color 0.3s ease;
}
```

---

# 58 — CSS Transform

Element ko move, rotate, scale etc. kar sakte hain.

## Scale

```css
.box:hover {
    transform: scale(1.1);
}
```

## Rotate

```css
.box:hover {
    transform: rotate(45deg);
}
```

## Translate

```css
.box:hover {
    transform: translateX(20px);
}
```

---

# 59 — CSS Animation

Animation ke liye `@keyframes` use hota hai.

```css
@keyframes move {

    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }

}
```

Apply:

```css
.box {
    animation: move 2s infinite;
}
```

---

# 60 — Animation Properties

```css
.box {
    animation-name: move;
    animation-duration: 2s;
    animation-delay: 1s;
    animation-iteration-count: infinite;
    animation-direction: alternate;
}
```

---

# 61 — CSS Variables

Reusable values define kar sakte hain.

```css
:root {
    --primary-color: #2563eb;
    --text-color: #333;
}
```

Use:

```css
button {
    background-color: var(--primary-color);
    color: white;
}

p {
    color: var(--text-color);
}
```

Benefits:

* Reusability
* Easy theme changes
* Maintainability

---

# 62 — Responsive Design

Responsive design ka matlab website different screen sizes par properly work kare.

Commonly:

* Desktop
* Tablet
* Mobile

ke liye layout adjust karte hain.

---

# 63 — Media Queries

Responsive CSS ke liye media queries use hoti hain.

```css
@media (max-width: 768px) {

    .container {
        flex-direction: column;
    }

}
```

Matlab screen width `768px` ya usse kam hone par ye CSS apply hogi.

---

# 64 — Mobile Responsive Example

```css
.container {
    display: flex;
    gap: 20px;
}

@media (max-width: 768px) {

    .container {
        flex-direction: column;
    }

}
```

Desktop:

```text
Box 1 | Box 2 | Box 3
```

Mobile:

```text
Box 1
Box 2
Box 3
```

---

# 65 — CSS Functions

## calc()

Calculation ke liye:

```css
.container {
    width: calc(100% - 40px);
}
```

## min()

```css
.container {
    width: min(90%, 1200px);
}
```

## max()

```css
.container {
    width: max(300px, 50%);
}
```

## clamp()

Responsive size ke liye useful:

```css
h1 {
    font-size: clamp(2rem, 5vw, 4rem);
}
```

---

# 66 — Overflow

Content container se bahar nikalne par control karne ke liye:

```css
.box {
    overflow: hidden;
}
```

Values:

```text
visible
hidden
scroll
auto
```

---

# 67 — Cursor

Mouse cursor style:

```css
button {
    cursor: pointer;
}
```

Common:

```text
pointer
default
not-allowed
grab
text
wait
```

---

# 68 — Opacity

Transparency:

```css
.box {
    opacity: 0.5;
}
```

Range:

```text
0 → completely transparent
1 → completely visible
```

---

# 69 — Box Shadow

```css
.card {
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
}
```

Format:

```text
horizontal
vertical
blur
color
```

---

# 70 — Text Shadow

```css
h1 {
    text-shadow: 2px 2px 5px gray;
}
```

---

# 71 — CSS Specificity

Agar multiple CSS rules same element par apply ho rahe hain to browser specificity calculate karta hai.

Generally:

```text
Inline style
     ↓
ID
     ↓
Class / Attribute / Pseudo-class
     ↓
Element
```

Example:

```css
p {
    color: blue;
}

.text {
    color: green;
}

#para {
    color: red;
}
```

HTML:

```html
<p id="para" class="text">
    Hello
</p>
```

ID selector ki specificity higher hai, isliye red apply hoga.

---

# 72 — !important

`!important` kisi declaration ko high priority dene ke liye use hota hai.

```css
p {
    color: red !important;
}
```

Lekin unnecessary use avoid karna chahiye because specificity manage karna difficult ho sakta hai.

---

# 73 — CSS Comments

Single-line/multiline CSS comment:

```css
/* This is a comment */
```

Example:

```css
/* Main heading */

h1 {
    color: blue;
}
```

---

# 74 — Common CSS Shorthand

Instead of:

```css
margin-top: 10px;
margin-right: 20px;
margin-bottom: 10px;
margin-left: 20px;
```

Use:

```css
margin: 10px 20px;
```

Padding:

```css
padding: 10px 20px;
```

Border:

```css
border: 1px solid black;
```

Background:

```css
background: black;
```

---

# 75 — CSS Reset

Browser default margins/paddings ko reset karne ke liye:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

Ye common starting CSS hai.

---

# 76 — Common CSS Project Structure

```text
my-project/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── logo.png
```

---

# 77 — Complete CSS Example

HTML:

```html
<!DOCTYPE html>

<html>

<head>

    <title>CSS Example</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <nav class="navbar">

        <h1 class="logo">My Website</h1>

        <div class="links">

            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>

        </div>

    </nav>

    <main>

        <section class="hero">

            <h2>Welcome to My Website</h2>

            <p>
                This is a simple responsive website.
            </p>

            <button>Get Started</button>

        </section>

    </main>

</body>

</html>
```

CSS:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
}

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;

    padding: 20px 50px;

    background-color: #222;
}

.logo {
    color: white;
}

.links {
    display: flex;
    gap: 20px;
}

.links a {
    color: white;
    text-decoration: none;
}

.links a:hover {
    color: #60a5fa;
}

.hero {
    min-height: 80vh;

    display: flex;
    flex-direction: column;

    justify-content: center;
    align-items: center;

    text-align: center;
}

.hero h2 {
    font-size: 40px;
    margin-bottom: 15px;
}

.hero p {
    margin-bottom: 20px;
}

.hero button {
    padding: 12px 25px;

    border: none;
    border-radius: 8px;

    background-color: #2563eb;
    color: white;

    cursor: pointer;

    transition: 0.3s;
}

.hero button:hover {
    background-color: #1d4ed8;
}

@media (max-width: 768px) {

    .navbar {
        padding: 20px;
    }

    .links {
        display: none;
    }

    .hero h2 {
        font-size: 30px;
    }

}
```

---

# 78 — Important CSS Properties Cheat Sheet

| Property                | Use                     |
| ----------------------- | ----------------------- |
| `color`                 | Text color              |
| `background-color`      | Background color        |
| `background-image`      | Background image        |
| `font-size`             | Font size               |
| `font-family`           | Font                    |
| `font-weight`           | Font thickness          |
| `text-align`            | Text alignment          |
| `text-decoration`       | Text decoration         |
| `width`                 | Width                   |
| `height`                | Height                  |
| `max-width`             | Maximum width           |
| `min-width`             | Minimum width           |
| `margin`                | Outside spacing         |
| `padding`               | Inside spacing          |
| `border`                | Border                  |
| `border-radius`         | Rounded corners         |
| `display`               | Layout/display behavior |
| `position`              | Positioning             |
| `top`                   | Top offset              |
| `right`                 | Right offset            |
| `bottom`                | Bottom offset           |
| `left`                  | Left offset             |
| `z-index`               | Stacking order          |
| `overflow`              | Overflow control        |
| `opacity`               | Transparency            |
| `box-shadow`            | Element shadow          |
| `text-shadow`           | Text shadow             |
| `cursor`                | Mouse cursor            |
| `transform`             | Transform element       |
| `transition`            | Smooth transition       |
| `animation`             | Animation               |
| `flex-direction`        | Flex direction          |
| `justify-content`       | Main-axis alignment     |
| `align-items`           | Cross-axis alignment    |
| `flex-wrap`             | Flex wrapping           |
| `gap`                   | Space between items     |
| `grid-template-columns` | Grid columns            |
| `grid-template-rows`    | Grid rows               |

---

# 79 — Important CSS Concepts Checklist

CSS complete karne se pehle ye topics aane chahiye:

* [ ] CSS introduction
* [ ] CSS syntax
* [ ] Inline CSS
* [ ] Internal CSS
* [ ] External CSS
* [ ] Selectors
* [ ] Classes
* [ ] IDs
* [ ] Colors
* [ ] Background
* [ ] Text properties
* [ ] Font properties
* [ ] CSS units
* [ ] Width/height
* [ ] Box model
* [ ] Margin
* [ ] Padding
* [ ] Border
* [ ] box-sizing
* [ ] Display
* [ ] Position
* [ ] z-index
* [ ] Flexbox
* [ ] Grid
* [ ] Pseudo-classes
* [ ] Pseudo-elements
* [ ] Transitions
* [ ] Transform
* [ ] Animations
* [ ] CSS variables
* [ ] Responsive design
* [ ] Media queries
* [ ] CSS functions
* [ ] Overflow
* [ ] Specificity
* [ ] Shorthand properties

---

# 80 — CSS Interview Questions

## Q1. What is CSS?

CSS stands for Cascading Style Sheets and is used to style and layout HTML elements.

## Q2. What are the three ways to apply CSS?

1. Inline CSS
2. Internal CSS
3. External CSS

## Q3. Difference between class and ID?

Class can be reused on multiple elements, while an ID is intended to uniquely identify an element.

## Q4. What is the CSS Box Model?

CSS Box Model consists of:

```text
Content
Padding
Border
Margin
```

## Q5. Difference between margin and padding?

`margin` creates space outside the element.

`padding` creates space inside the element, between content and border.

## Q6. What is Flexbox?

Flexbox is a one-dimensional CSS layout system used to arrange and align elements in rows or columns.

## Q7. What is CSS Grid?

CSS Grid is a two-dimensional layout system used to create layouts using rows and columns.

## Q8. Difference between Flexbox and Grid?

Flexbox is mainly one-dimensional, while Grid is two-dimensional.

## Q9. What is `position: absolute`?

It positions an element relative to its nearest positioned ancestor.

## Q10. What is `z-index`?

It controls the stacking order of overlapping elements within the relevant stacking context.

## Q11. What is a media query?

Media queries allow CSS to change based on screen/device conditions and are commonly used for responsive design.

## Q12. What is `box-sizing: border-box`?

It makes the declared width and height include the element's padding and border.

## Q13. What is CSS specificity?

Specificity determines which CSS rule has higher priority when multiple rules target the same element.

## Q14. What is a pseudo-class?

A pseudo-class targets a special state of an element.

Example:

```css
button:hover {
    background-color: blue;
}
```

## Q15. What is a pseudo-element?

A pseudo-element targets a specific part of an element.

Example:

```css
p::first-letter {
    font-size: 30px;
}
```

---

# 81 — CSS Practice Questions

## Practice 1 — Profile Card

Create a profile card containing:

* Profile image
* Name
* Job title
* Description
* Social media buttons

Use:

```text
border
border-radius
padding
margin
box-shadow
```

---

## Practice 2 — Navbar

Create a responsive navbar containing:

* Logo
* Home
* About
* Services
* Contact

Use Flexbox.

---

## Practice 3 — Product Cards

Create 6 product cards.

Use CSS Grid:

```css
grid-template-columns: repeat(3, 1fr);
```

Make the layout responsive for mobile.

---

## Practice 4 — Login Form

Create:

* Email
* Password
* Remember me
* Login button
* Forgot password link

Use:

* Input styling
* Focus
* Button hover
* Border radius
* Box shadow

---

## Practice 5 — Responsive Portfolio

Create a complete portfolio website containing:

```text
Navbar
Hero
About
Skills
Projects
Contact
Footer
```

Desktop, tablet aur mobile tino screen sizes ke liye responsive banao.

---

# 82 — Final Learning Path

HTML ke baad:

```text
HTML
  ↓
CSS
  ↓
JavaScript
  ↓
DOM
  ↓
React
  ↓
Node.js
  ↓
Express.js
  ↓
MongoDB
  ↓
MERN Stack
```

CSS me sabse important practical topics:

```text
Selectors
    ↓
Box Model
    ↓
Flexbox
    ↓
Grid
    ↓
Position
    ↓
Responsive Design
    ↓
Media Queries
    ↓
Transitions
    ↓
Animations
```

In topics ko strong karna MERN development ke liye bahut important hai.

```
```
