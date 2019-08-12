# JavaScript

## Table of Content
01. [Introduction](#01-Introduction) 
    - 1\. History
    - 2\. Summary
    - 3\. Survey
02. [Objectives](#02-Objectives) 
    - **1\. Know**  JavaScript
    - **2\. Understand**  JavaScript
    - **3\. Do** JavaScript
    - **4\. Certification** JavaScript
03. [Requirements](#03-Requirements) 
    - 1\. Prerequisites
    - 2\. Tools
04. [Getting started](#04-Getting-Started)
    - 1\. Create JavaScript File
    - 2\. Integrate inside HTML 
    - 3\. Commenting
    - 4\. Console
05. [Debugging](#05-Debugging)
06. [Syntax and Grammar](#06-Syntax-and-Grammar)
    - 1\. Statements
    - 2\. Semicolons
    - 3\. Comments
07. [Variable and Constant](#07-Variable-and-Constant) 
    - 1\. Declaration
    - 2\. Assignment
    - 3\. Scope
08. [Data Types](#08-Data-Types) 
    - 1\. Number 
    - 2\. String
    - 3\. Boolean
    - 4\. Null
    - 5\. Undefined
    - 6\. Object
    - 7\. Symbol
    - 8\. Typeof
    - 9\. Conversion
09. [Operators](#09-Operators) 
    - 1\. Arithmetic
    - 2\. Comparisons
    - 3\. Logical
10. [Conditional](#10-Conditional) 
    - 1\. if
    - 2\. if else
    - 3\. if else if
    - 4\. ternary
    - 5\. switch
11. [Loops](#11-Loops) 
    - 1\. while
    - 2\. do while
    - 3\. for
    - 4\. foreach
    - 5\. map
12. [Functions](#12-Functions) 
    - 1\. Function
    - 2\. Arrow Function
13. [OOP](#13-OOP) 
    - 1\. Class
    - 2\. Object
14. [Projects](#14-Projects) 
15. [Courses and Certifications](#15-courses-and-certifications) 
    - 1\. Free
    - 2\. Freemium (Free and Paid)
    - 3\. Paid
16. [Road Map](#16-Road-Map) 
17. [References](#17-References) 
    - 1\. Documentations
    - 2\. Style Guides
    - 3\. Ebooks
    - 4\. Playground

----

## 01. Introduction
  - ### 1\. History
    - 1\. Created by Brendan Eich in 1995, when he was working at Netscape Navigator
    - 2\. Originally called LiveScript, but changed to JavaScript as a marketing decision along the popularity Java at the time
    - 3\. A high-level programming language
    - 4\. Very different from Java
  - ### 2\. Summary
    - 1\. Full integration with HTML/CSS
    - 2\. Light and Fast
    - 3\. Cross Platform
    - 4\. Fullstack: Front-end and Back-end
  - ### 3\. Survey
      - 1\. [IEEE - The Top Programming Languages 2018](https://spectrum.ieee.org/ns/IEEE_TPL_2018/index/2018/1/1/1/1/1/50/1/50/1/50/1/30/1/30/1/30/1/20/1/20/1/5/1/5/1/20/1/100/)
      - 2\. [Tiobe Index - June 2019](https://www.tiobe.com/tiobe-index/)
      - 3\. [StackOverFlow - Survey 2019](https://insights.stackoverflow.com/survey/2019)

[^ top](#table-of-content)

----

## 02. Objectives
  - 1\. **Know** JavaScript
  - 2\. **Understand** JavaScript
  - 3\. **Do** JavaScript
  - 4\. **Certification** JavaScript

[^ top](#table-of-content)

----

## 03. Requirements
  - ### 1\. Browsers
    - 1\. [Google - Chrome](https://www.google.com/chrome/)
    - 2\. [Mozilla - Firefox](https://www.google.com/chrome/)
    - 3\. [Opera](https://www.opera.com/)
  - ### 2\. Text Editors
    - 1\. [Adobe - Brackets](http://brackets.io/)
    - 2\. [GitHub - Atom](https://atom.io/)
    - 3\. [Microsoft - Visual Studio Code](https://code.visualstudio.com/)
    - 4\. [Sublime Text](https://www.sublimetext.com/)
  - ### 3\. Text Editors Online (optional)
    - 1\. [Coder](https://coder.com/)
    - 2\. [CodeSandBox](https://codesandbox.io/)
    - 3\. [LiveWeave](https://liveweave.com/)
    - 4\. [Repl](https://repl.it/)
    - 5\. [StackBlitz](https://stackblitz.com/)
    - 6\. [Mozilla - Thimble](https://thimble.mozilla.org/en-US/)
    
  - ### 4\. Browser Developer Tools
    - JavaScript Console

[^ top](#table-of-content)

----

## 04. Getting Started
  - ### 1\. JavaScript File
    - 1\. Create folder `latihan`
    - 2\. Create file `script.js` inside the folder  
      ```
      |-- latihan
          |-- script.js
      ```
    - 3\. Type these codes inside the file:
      ```javascript
        let hour = 12;
        let minute = 30;

        if (hour == 12 && minute == 30) {
          let result = "The time is 12:30";
          console.log(result);
        }  
      ```
  - ### 2\. HTML Integration
    - 1\. Create file `index.html` inside the folder
      ```
      |-- latihan  
          |-- index.html
          |-- script.js
      ```
    - 2\. Call the JavaScript file
      ```html
      <html>
        <head>
            <title>Latihan JavaScript</title>
            <!-- Call the JavaScript file -->
            <script src="script.js"></script>
        </head>
        <body>
            
        </body>
      </html>
      ```
  - ### 3\. JavaScript Console
    - 1\. Browser Developer Console (F12)

  - ### 4\. Exercises
    - 1\. Create 

[^ top](#table-of-content)

----

## 05. Debugging
  - ### JavaScript Console  
    Berlaku untuk hampir semua browser, untuk memunculkan `Console`, pilih salah satu cara berikut:
      - #### Tekan tombol keyboard `F12` atau `Fn + F12`.
      - #### Klik kanan di elemen mana pun, pilih `Inspect`, lalu pilih `Console`.
      - #### [Mac] Tekan tombol keyboard bersamaan `Command + Option + i`.
      - #### [Linux dan Windows] Tekan tombol keyboard bersamaan `Ctrl + Shift + i`.
  - ### Referensi
      - [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/)
      - [Firefox DevTools](https://developer.mozilla.org/en-US/docs/Tools)
      - [Microsoft - DevTools](https://docs.microsoft.com/en-us/microsoft-edge/devtools-guide)
  - ### Exercises
    - 1\. Create

[^ top](#table-of-content)

----

## 06. Syntax and Grammar
  - ### 1\. Statements
    ```javascript
    let name = nama;
    ```
  - ### 2\. Keywords
    - 1\. [WebPlatform - JavaScript Reserved Keywords](https://webplatform.github.io/docs/javascript/reserved_words/)
  - ### 3\. Semicolon
    ```javascript
    // It works with semicolon
    let firstName = namaAwal;

    // It works without semicolon as well
    let lastName = namaBelakang
    ```
  - ### 4\. Comment
    ```javascript
    // This is one line comment
    let name = nama;

    /*
    These are multi-line comment
    These are multi-line comment
    */
    let email = email;

    /* 
    Comment can help us to deactivate the code
    let name = nama;
    let email = email;
    */  
    ```
  - ### Exercises
    - 1\. Create

[^ top](#table-of-content)

----

## 07. Variable and Constant
  - ### 1\. Declaration
    ```javascript
    let username;
    let password;
    ```

  - ### 2\. Assignment
    ```javascript
    let alas = 100;
    let tinggi = 200;

    const phi = 3.14;
    const version = 1.0;
    ```
  - ### 3\. Scope
    ```javascript
    let count = 0;

    if (count != 0) {
      count = 10; 
    }

    console.log(count);
    ```

  - ### Exercises
    - 1\. Create
    

[^ top](#table-of-content)

----

## 08. Data Types
  - ### 1\. Number
    ```javascript
    // The number type represents integer and floating numbers
    let age = 24;
    let temperature = 28.5;
    ```
  - ### 2\. String
    ```javascript
    // A string is surrounded by single or double quotes
    let name = 'Vin Diesel';
    let alias = "Mat Solar";
    ```
  - ### 3\. Boolean
    ```javascript 
    let logout = false;
    let login = true;
    ```
  - ### 4\. Null
    ```javascript
    let isi = null; 
    ```
  - ### 5\. Undefined
    ```javascript
    let motor;
    console.log(motor); // "undefined"
    ```
  - ### 6\. Object
    ```javascript
      var person = {
        firstName: "John",
        lastName: "Doe",
        age: 50,
        eyeColor: "blue"
      };
    ```
  - ### 7\. Symbol
  - ### 8\. Array
    ```javascript
    var program = ["Python", "JavaScript"];
    ```
  - ### 9\. Typeof
    ```javascript
    // typeof supports without parentheses
    typeof undefined // "undefined"
    typeof 124       // "number"
    typeof true      // "boolean"
    typeof "true"    // "string"

    // typeof also supports with parentheses
    typeof(undefined) // "undefined"
    typeof(124)       // "number"
    typeof(true)      // "boolean"
    typeof("true")    // "string"
    ```
  - ### 9\. Conversions
    ```javascript
    let angka = 1;
    console.log(typeof angka);  // "number"

    let angka = String(angka);  // to string
    console.log(typeof angka);  // "string"

    let angka = Boolean(angka); // to number
    console.log(typeof angka);  // "boolean"
    ```
- ### Exercises
    - 1\. Buatlah Otentitfikasi
    

[^ top](#table-of-content)

----

## 09. Operators
  - ### 1\. Arithmetics
    ```javascript
    // Addition
    let x = 5;
    let y = 2;
    let z = x + y;

    // Subtracting
    var x = 5;
    var y = 2;
    var z = x - y;

    // Multiflying
    let x = 5;
    let y = 10;
    let z = x * y;

    //  Divisionn
    let x = 5;
    let y = 10;
    let z = x / y;

    // Modulus
    let x = 50;
    let y = 10;
    let z = x % y;
    ```
  - ### 2\. Comparison
    ```javascript
    alert( name = password); // true
    ```

  - ### 4\. Logical
    ```javascript
    // OR
    alert( true || true );   // true
    alert( false || true );  // true
    alert( true || false );  // true
    alert( false || false ); // false

    // AND
    let hour = 12;
    let minute = 30;

    if (hour == 12 && minute == 30) {
      alert( 'The time is 12:30' );
    }

    // NOT
    alert( !true ); // false
    alert( !0 ); // true
    ```

  - ### Exercises
      - 1\. Create
    

[^ top](#table-of-content)

----

## 10. Conditional
  - ### 1\. if
    ```javascript
    if (year == 2015) {
      alert( "That's correct!" );
      alert( "You're so smart!" );
    }
    
  - ### 2\. if else
    ```javascript
    if (hour < 18) {
      greeting = "Good day";
    } else {
      greeting = "Good evening";
    }

    ```
  - ### 3\. Ternary
    ```javascript
    var voteable = (age < 18) ? "Too young":"Old enough";
    ```
  - ### 4\. if else if
  - ### 5\. switch
  - ### Exercises
    - 1\. Create
    

[^ top](#table-of-content)

----

## 11. Loops
  - ### 1\. While
    ```javascript
    let i = 0;
    while (i < 3) { // shows 0, then 1, then 2
      alert( i );
      i++;
    }
    ```
  - ### 2\. Do While
    ```javascript
    let i = 0;
    do {
      alert( i );
      i++;
    } while (i < 3);
    ```
  - ### 3\. For
    ```javascript
    for (let i = 0; i < 3; i++) { // shows 0, then 1, then 2
      alert(i);
    }
    ```
  - ### 4\. Foreach
  - ### 5\. Map
  - ### Exercises
    - 1\. Create
    

[^ top](#table-of-content)

----

## 12. Functions

  ```javascript
    // Function Menampilkan Pesan
    function showMessage(name) {
      document.write("Hello " + name);
    }
    showMessage("Yudi");

    // Function Menghitung Luas Segitiga
    function hitungLuasSegitiga(alas, tinggi) {
      let luas = alas * tinggi / 2;
      document.write("Luas dengan alas " + alas);
      document.write("dan tinggi " + tinggi);
      document.write(luas);
    }
    hitungLuasSegitiga(10, 20)
  ```
  - ### Exercises
    - 1\. Create
    

[^ top](#table-of-content)

----

## 13. OOP
  - ### 1\. Class
  - ### 2\. Object
  - ### 3\. Exercises  

[^ top](#table-of-content)

----

## 14. Projects
  - ### 1\. JavaScript 30 Days         
      - 1\. [Video](https://javascript30.com/)
      - 2\. [GitHub](https://github.com/wesbos/JavaScript30)

[^ top](#table-of-content)

----

## 15. Courses and Certifications
  - ### 1\. Free
      - 1\. [FreeCodeCamp](https://www.freecodecamp.org/)
      - 2\. [SoloLearn - JavaScript](https://www.sololearn.com/Course/JavaScript/)

  - ### 2\. Freemium (Free and Paid)
    - 1\. [Google - Certification](https://developers.google.com/training/certification/)
    - 2\. [Code Academy - JavaScript](https://www.codecademy.com/catalog/language/javascript)
    - 3\. [Coursera - JavaScript](https://www.coursera.org/courses?query=javascript&)
    - 3\. [edX - JavaScript](https://www.edx.org/course?search_query=javascript)
    - 4\. [Udacity - JavaScript](https://www.udacity.com/courses/all?loficalord=javascript)
    - 5\. [Udemy - JavaScript](https://www.udemy.com/courses/search/?src=ukw&q=javascript)

  - ### 3\. Paid
    - 1\. [LinkedIn - JavaScript](https://www.linkedin.com/learning/search?keywords=javascript)
    - 2\. [Microsoft - MCSA](https://www.microsoft.com/en-us/learning/mcsa-web-applications-certification.aspx)

[^ top](#table-of-content)

----

## 16. Road Map
  - 1\. [Vanilla JS](http://vanilla-js.com/)
  - 2\. [jQuery](https://jquery.com/) or [Sizzle JS](https://sizzlejs.com/) (optional)
  - 3\. [AJAX](https://developer.mozilla.org/en-US/docs/Web/Guide/AJAX)
  - 4\. [Node JS](https://nodejs.org/en/)
  - 5\. [Facebook - React JS](https://reactjs.org/) or [Preact](https://preactjs.com/)
  - 6\. [Facebook - React Native](https://facebook.github.io/react-native/)
  - 7\. [Vue JS](https://vuejs.org/)
  - 8\. [Google - Angular](https://angular.io/)
  - 9\. [Native Script](https://www.nativescript.org/)
  - 10\. [Google - Polymer](https://www.polymer-project.org/) (optional)
  - 11\. [Google - Dart](https://dart.dev/)
  - 12\. [Google - Flutter](https://flutter.dev/)

[^ top](#table-of-content)

----

## 17. References
  - ### 1\. Documentations
      - 1\. [DevDocs - JavaScript](https://devdocs.io/javascript/)
      - 2\. [Mozilla - JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
      - 3\. [JavaScript.info](http://javascript.info/)
      - 4\. [W3Schools - JavaScript](https://www.w3schools.com/js/)
  - ### 2\. Style Guides
      - 1\. [AirBnb - JavaScript Style Guide](https://github.com/airbnb/javascript)
      - 2\. [Google - JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html)
      - 3\. [Idiomatic - JavaScript Style Guide](https://github.com/rwaldron/idiomatic.js)
      - 4\. [Standard - JavaScript Style Guide](https://standardjs.com/)
      - 5\. [TheRightWay - JavaScipt The Right Way](http://jstherightway.org/)
  - ### 3\. Ebooks
    - 1\. [JS Books](https://jsbooks.revolunet.com/)
    - 2\. [PacktPub](https://www.packtpub.com/free-learning)
  - ### 4\. Playground
      - 1\. [CodePen - JavaScript](https://codepen.io/tag/javascript/)
      - 2\. [Google - Codelabs](https://codelabs.developers.google.com/)
  

[^ top](#table-of-content)