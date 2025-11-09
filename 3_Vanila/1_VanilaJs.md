## 🔹🔹1.Javascript Fundamentals & Basics

#### 1. What is JavaScript? How is it different from Java?

- JavaScript is a high level interpreted programming language used to create dynamic and interactive effects on web pages.

- Although its name sounds similar to Java, they are completely different languages. Java is a compiled, object-oriented language used for building complex applications, whereas JavaScript is interpreted and primarily used for web development.

#### 2.What are primitive and non-primitive data types in JS?

- Primative data types are basic data types predefined by the language,they are immutable and store actual values.

Exp: Number, String, Boolean, Undefined, Null, Symbol, BigInt.

- Non-Primitive data type are complex data types that store references to values and they are mutable.
  Exp: Array, Objects ,Function

#### 3.What is the difference between var, let, and const?

    In JavaScript, var, let, and const are used for variable declarations. var is function-scoped and allows redeclaration and reassignment. let and const are block-scoped; let allows reassignment but no redeclaration, while const allows neither redeclaration nor reassignment.

    ```jsx

//var – Function Scoped, Redeclaration & Reassignment Allowed
function demoVar() {
var a = 10;
var a = 20; // ✅ Redeclaration allowed
a = 30; // ✅ Reassignment allowed
console.log(a); // Output: 30
}
demoVar();
if (true) {
var b = 100;
}
console.log(b); // ✅ 100 (still accessible outside the block)

//🔹 let – Block Scoped, Reassignment Allowed, Redeclaration ❌ Not Allowed
function demoLet() {
let x = 5;
// let x = 10; ❌ Error: Identifier 'x' has already been declared
x = 15; // ✅ Reassignment allowed
console.log(x); // Output: 15
}
demoLet();
//🔹 const – Block Scoped, ❌ No Redeclaration, ❌ No Reassignment
const z = 42;
// const z = 100; ❌ Error: Identifier 'z' has already been declared
// z = 99; ❌ Error: Assignment to constant variable
console.log(z); // ✅ 42

    ```

#### 4.What is the difference between undefined and null?

In JavaScript, undefined means a variable is declared but not assigned a value and null is an assigned value that represents "no value" or "empty". typeof undefined is 'undefined', but typeof null is 'object'. Also, undefined == null is true, but undefined === null is false because their types are different.

#### 5.What is NaN? How to check if a value is NaN?

In JavaScript, NaN stands for "Not-a-Number" and represents an invalid number result. We can check if a value is NaN using isNaN(value) or Number.isNaN(value).

```Javascript
let result = 0 / 0;
console.log(result); // NaN

let invalidOperation = Math.sqrt(-1);
console.log(invalidOperation); // NaN

let failedParse = parseInt("hello");
console.log(failedParse); // NaN

//..........................
console.log(isNaN("hello"));  // true   (because "hello" becomes NaN)
console.log(isNaN(123));      // false
console.log(isNaN(NaN));      // true
console.log(isNaN(undefined)); // true (because undefined becomes NaN)


console.log(Number.isNaN("hello"));   // false
console.log(Number.isNaN(123));       // false
console.log(Number.isNaN(NaN));       // true
console.log(Number.isNaN(undefined)); // false

```

#### 6.Explain the difference between == and === in Javascript?

In JavaScript, loose equality (==) checks for value equality with type coercion, so different types can be considered equal. On the other hand, is strict equality (===) checks for both value and type equality, without type coercion.

```javascript
console.log(5 == '5'); // true ✅  (string "5" is converted to number 5)
console.log(5 === '5'); // false ❌ (number vs. string, types are different)

console.log(null == undefined); // true ✅ (they're loosely equal)
console.log(null === undefined); // false ❌ (different types)

console.log(true == 1); // true ✅ (true is converted to 1)
console.log(true === 1); // false ❌ (boolean vs. number)

console.log(0 == false); // true ✅ (false becomes 0)
console.log(0 === false); // false ❌ (number vs. boolean)
```

#### 7.What is Hoisting in JavaScript?

Hoisting is JavaScript's behavior of moving variable and function declarations to the top of their scope before executing the code.
var and function declarations are hoisted and initialized.
let and const are hoisted but not initialized, so accessing them before declaration throws a ReferenceError.

```javascript
// var: Can be used before declaring (but starts as undefined).
// let/const: Can’t be used before declaring (throws an error).

// Functions:
// function foo() {}: Works even if called before declaring.
// const foo = function() {}: Must be declared before calling.

console.log(a); // undefined (var)
var a = 5;

console.log(b); // ReferenceError (let/const)
let b = 10;
// function declaration hoisted
sayHello(); // Works (function is hoisted)

function sayHello() {
  console.log('Hello!');
}
//function expression not hoisted.
sayHi(); // ❌ Error (sayHi is not defined yet)

const sayHi = function () {
  console.log('Hi!');
};
```

#### 8.What is the difference between global,function and block scope?

In JavaScript, global scope means variables are accessible everywhere. Function scope limits access to within the function. Block scope restricts variables to the block {} where they are defined, using let or const.

```javascript
// 🌍 Global Scope
let globalVar = 'I am global';

function myFunction() {
  // 🔧 Function Scope
  let functionVar = 'I am inside a function';

  if (true) {
    // 🔒 Block Scope
    let blockVar = 'I am inside a block';
    console.log(blockVar); // ✅ Accessible here
    console.log(functionVar); // ✅ Accessible here
    console.log(globalVar); // ✅ Accessible here
  }

  // console.log(blockVar);    // ❌ Error: blockVar is not defined
}

myFunction();

// console.log(functionVar);   // ❌ Error: functionVar is not defined
console.log(globalVar); // ✅ Accessible here
```

#### 9.Explain 'this' keyword in JavaScript with examples.

this refers to the object that is currently executing the function. In global scope, this refers to the global object (window). Inside an object method, this refers to that object. In a regular function, this is undefined in strict mode. Arrow functions don’t have their own this; they inherit it from the parent scope.

```JavaScript
//1
console.log(this); // In browser: refers to the global object (window)
//2.
const person = {
  name: "Alice",
  greet() {
    console.log(this.name); // "Alice"
  }
};

person.greet(); // this refers to `person` object

// 3
function show() {
  console.log(this); // In non-strict: global (window), in strict: undefined
}
show();

"use strict";
function strictShow() {
  console.log(this); // undefined
}
strictShow();
//4
const person2 = {
  name: "Bob",
  greet: () => {
    console.log(this.name); // undefined (arrow function doesn't bind `this`)
  }
};

person2.greet(); // `this` refers to global scope, not `person2`

// Fix with regular function:
const person3 = {
  name: "Charlie",
  greet() {
    const inner = () => {
      console.log(this.name); // "Charlie" - inherited from `greet` method
    };
    inner();
  }
};

person3.greet();

```

## 🔹🔹2.Functions In Javascript

#### 10.What is the purpose of the return statement in a function?

The return statement ends a function’s execution and sends back a value to the caller. If no return is specified, the function returns undefined by default.

#### 11.What is the difference between function declaration and function expression?

1. A Function Declaration is a function that is defined using the function keyword with a name and can be accessed anywhere within its scope due to hoisting.

```javascript
greet(); // ✅ Works due to hoisting
function greet() {
  console.log('Hello!');
}
```

2. A Function Expression is a function that is assigned to a variable, making it available only after its definition. Unlike declarations, function expressions are not hoisted.

```javascript
greet(); // ❌ Error: Cannot access before initialization
const greet = function () {
  console.log('Hello!');
};
```

#### 12.What are Arrow Functions? How are they different from regular functions?

Arrow functions (=>) are a shorter way to write functions in JavaScript. Unlike regular functions, they do not have their own this and instead inherit it from the surrounding scope . They also do not have the arguments object and are not suitable for object methods.

```javascript
//1
// Regular function
function add(a, b) {
  return a + b;
}

// Arrow function
const addArrow = (a, b) => a + b;

console.log(add(2, 3)); // 5
console.log(addArrow(2, 3)); // 5
//....................
//2
const user = {
  name: 'Alice',
  regularGreet: function () {
    console.log('Regular:', this.name); // "Alice"
  },
  arrowGreet: () => {
    console.log('Arrow:', this.name); // undefined (this is from global scope)
  },
};

user.regularGreet(); // ✅ Correct: "Alice"
user.arrowGreet(); // ❌ Incorrect: `this` doesn't refer to `user`
//3...........................
function regularFunc() {
  console.log(arguments); // works
}

const arrowFunc = () => {
  console.log(arguments); // ❌ ReferenceError
};

regularFunc(1, 2, 3);
// arrowFunc(1, 2, 3); // Uncommenting this causes an error
```

#### 13.What are Callback Functions?

A callback function is a function passed as an argument to another function and executed later.

```javascript
// Callbacks are commonly used for asynchronous operations like API requests, event handling, and timers.
function greet(name, callback) {
  console.log('Hello, ' + name);
  callback(); // Calling the passed function
}

function sayBye() {
  console.log('Goodbye!');
}

greet('John', sayBye);
// Output:
// Hello, John
// Goodbye!
```

#### 14.What are Higher-Order Functions? Give examples.

A Higher-Order Function (HOF) is a function that takes another function as an argument or returns a function.

```javascript
//These are commonly used for abstraction, callbacks, and functional programming.

// Higher-order function that takes a function as an argument
function operate(a, b, callback) {
  return callback(a, b);
}

function add(x, y) {
  return x + y;
}

console.log(operate(5, 3, add)); // 8
```

#### 15.What is a Closure? Give an example.

A closure is a function that remembers the variables from its outer scope even after the outer function has finished execution.

```javascript
function outerFunction(outerVar) {
  return function innerFunction(innerVar) {
    console.log(`Outer: ${outerVar}, Inner: ${innerVar}`);
  };
}

const closureExample = outerFunction('Hello');
closureExample('World'); // Output: Outer: Hello, Inner: World
```

#### 16.What is an Immediately Invoked Function Expression (IIFE)?

An Immediately Invoked Function Expression (IIFE) is a function that runs immediately after being defined

```javaScript
(function() {
  console.log("This function runs immediately!");
})();

```

## 🔹🔹3.Objects, Arrays & Looping

#### 17.What are JavaScript objects, and how are they different from arrays?

1. Answer:In JavaScript, an object is a collection of properties, where each property is a key-value pair. Objects are used to store data and functions, making them essential for creating complex data structures.

```javaScript
let person = {
  name: "John",
  age: 25,
  job: "Developer"
};

console.log(person.name); // Output: "John"


```

2. Answer:In JavaScript, an array is a data structure that can hold multiple values in a single variable, . Arrays can contain elements of any type, including numbers, strings, objects, and even other arrays.

```javaScript
let numbers = [10, 20, 30, 40];
console.log(numbers[0]); // Output: 10

```

#### 18.What are array methods like map(), filter(), reduce(), forEach()? Explain with examples.

```javaScript
//1 map()
// Returns a new array where each element is modified based on a function.
let numbers = [1, 2, 3, 4, 5];
// Multiply each number by 2
let doubled = numbers.map(num => num * 2);
console.log(doubled); // Output: [2, 4, 6, 8, 10]

//2 filter()
// Returns a new array with elements that pass a condition (predicate function).
let ages = [10, 25, 17, 30, 15];
// Get only adults (age 18+)
let adults = ages.filter(age => age >= 18);
console.log(adults); // Output: [25, 30]


// 3 reduce()
// Reduces an array to a single value (sum, max, min, etc.).
let numbers = [1, 2, 3, 4, 5];
// Sum of all numbers
let total = numbers.reduce((acc, num) => acc + num, 0);
console.log(total); // Output: 15

// 4 forEach()
// Executes a function for each element but does not return a new array.
let fruits = ["Apple", "Banana", "Cherry"];
fruits.forEach(fruit => console.log(fruit));
// Output:
// Apple
// Banana
// Cherry

```

#### 19.How can you iterate through the properties of an object?

```javaScript
// 1 Using for...in Loop (Best for Objects)


let person = { name: "Alice", age: 30, job: "Developer" };

for (let key in person) {
  console.log(key + ":", person[key]);
}

// 2 Using Object.keys() (Get All Keys)

Object.keys(person).forEach(key => {
  console.log(key + ":", person[key]);
});

 //3 Using Object.values() (Get All Values)
console.log(Object.values(person));

Output:

["Alice", 30, "Developer"]

// 4 Using Object.entries() (Get Key-Value Pairs)



Object.entries(person).forEach(([key, value]) => {
  console.log(key + ":", value);
});
```

#### 20.What is the difference between for, for...in, and for...of loops?

```javaScript
//1 for Loop
//  Used for iterating arrays when you need control over the index.

let numbers = [10, 20, 30];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
// 2 for...in Loop
//   Used for objects to iterate over property names.


let person = { name: "Alice", age: 30, job: "Developer" };

for (let key in person) {
  console.log(key + ":", person[key]);
}
// 2 for...of Loop
//  Works with arrays, strings, Maps, Sets, and other iterables.
//  Directly iterates over values instead of indexes.

let numbers = [10, 20, 30];

for (let num of numbers) {
  console.log(num);
}

```

#### 21.What are Object.keys(), Object.values(), and Object.entries()?

```javaScript
let person = { name: "Alice", age: 30, job: "Developer" };

//1️⃣ Object.keys() – Get an Array of Keys
console.log(Object.keys(person));

//Output:
//["name", "age", "job"]
// Useful when you need just the property names.


//2️⃣ Object.values() – Get an Array of Values
console.log(Object.values(person));

//Output
//["Alice", 30, "Developer"]
// Useful when you need just the property values.

//3️⃣ Object.entries() – Get an Array of Key-Value Pairs
console.log(Object.entries(person));

//Output:
//[ ["name", "Alice"], ["age", 30], ["job", "Developer"] ]
// Useful when looping through both keys and values together.
```

#### 22.Explain the difference between shallow copy and deep copy of objects.

1. A shallow copy creates a new object, but nested objects (references) are still linked to the original object.

```javaScript
let obj1 = { name: "Alice", details: { age: 30 } };

// Shallow copy using spread operator
let obj2 = { ...obj1 };

// Modify nested property
obj2.details.age = 40;

console.log(obj1.details.age); // ❌ 40 (Also changes in obj1)
console.log(obj2.details.age); // ✅ 40

```

2. A deep copy creates a completely independent copy, including all nested objects.

```javaScript
let obj1 = { name: "Alice", details: { age: 30 } };

// Deep copy using JSON
let obj2 = JSON.parse(JSON.stringify(obj1));

obj2.details.age = 40;

console.log(obj1.details.age); // ✅ 30 (Remains unchanged)
console.log(obj2.details.age); // ✅ 40

```

## 🔹🔹4.Prototypes & Object-Oriented JavaScript

#### 23.What is the prototype chain?

In JavaScript, the prototype chain is a mechanism that allows objects to inherit properties and methods from other objects.

```javaScript
//Every JavaScript object has an internal property called [[Prototype]],
let person = {
  greet: function() {
    console.log("Hello!");
  }
};
let student = Object.create(person); // student inherits from person
student.name = "John";

console.log(student.name);  // ✅ "John" (Own property)
student.greet();            // ✅ "Hello!" (Inherited from person)

// Since student doesn’t have a greet() method, JavaScript looks up the prototype chain and finds it in person.
```

#### 24.What are classes in JavaScript? How do they work?

Classes in JavaScript are blueprints for creating objects.

```javaScript
// 1️⃣ Defining a Class

// A class is created using the class keyword.

class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    console.log(`Hello, my name is ${this.name}.`);
  }
}

// Creating an instance
const john = new Person("John", 25);
john.greet(); // Output: Hello, my name is John.

// The constructor() method initializes object properties.
//  Methods inside a class are automatically added to the prototype.

// 2️⃣ Class Inheritance (Extending a Class)

// A class can inherit from another class using extends.

class Student extends Person {
  constructor(name, age, grade) {
    super(name, age); // Calls the parent class constructor
    this.grade = grade;
  }

  study() {
    console.log(`${this.name} is studying in grade ${this.grade}.`);
  }
}

const alice = new Student("Alice", 20, "10th");
alice.greet(); // ✅ Inherited from Person
alice.study(); // ✅ Alice is studying in grade 10th.

// super() calls the parent class’s constructor.


// 3️ Getters and Setters

class Car {
  constructor(brand) {
    this._brand = brand;
  }

  get brand() {
    return this._brand;
  }

  set brand(newBrand) {
    this._brand = newBrand;
  }
}

const myCar = new Car("Toyota");
console.log(myCar.brand); // ✅ Toyota
myCar.brand = "Honda";
console.log(myCar.brand); // ✅ Honda

//  Getters and setters allow controlled access to properties.

```

#### 25.Explain inheritance in JavaScript.

Inheritance in JavaScript allows a class (child) to inherit properties and methods from another class (parent) using the extends keyword. The super keyword is used to call the parent class’s constructor.

```javaScript
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(`${this.name} makes a sound`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // Calls parent constructor
    this.breed = breed;
  }
  bark() {
    console.log(`${this.name} barks!`);
  }
}

const dog = new Dog("Buddy", "Labrador");
dog.speak(); // Buddy makes a sound (inherited)
dog.bark();  // Buddy barks!

```

## 🔹🔹5.Asynchronous JavaScript

#### 26.Difference between synchronous and asynchronous JavaScript?

Synchronous JavaScript executes code line by line, one after another, where each operation waits for the previous one to finish before starting.

Asynchronous JavaScript, on the other hand, allows tasks to run independently without blocking the rest of the program. It enables other operations to continue running while waiting for a task.

```javaScript
//Synchornous
console.log("Task 1");
console.log("Task 2");
console.log("Task 3");
console.log("Task 1");
//Asynchornous
setTimeout(() => {
  console.log("Task 2"); // Runs after 2 seconds
}, 2000);

console.log("Task 3");

```

#### 27.What is the Event Loop in JavaScript?

The Event Loop is a mechanism that allows JavaScript to perform non-blocking, asynchronous operations despite being single-threaded. It manages the Call Stack, Web APIs, and Callback Queue.

```javaScript

//Example1
 console.log("Start");

setTimeout(() => {
  console.log("Inside setTimeout");
}, 0);

console.log("End");
// অতএব, ইভেন্ট লুপের কাজ:

// কল স্ট্যাক সিঙ্ক্রোনাস কাজগুলো এক্সিকিউট করে।
//ওয়েব এপিআই অ্যাসিঙ্ক্রোনাস কাজগুলো করে এবং কলব্যাক কিউতে ফাংশন রাখে।
// ইভেন্ট লুপ কল স্ট্যাক ফাঁকা হলে কলব্যাক কিউ থেকে ফাংশন নিয়ে কল স্ট্যাকে ঢুকিয়ে কাজ চালিয়ে যায়।

//এভাবে ইভেন্ট লুপ অ্যাসিঙ্ক্রোনাস কোড এক্সিকিউট করতে সাহায্য করে, যা মূল থ্রেডকে ব্লক না করে অন্যান্য কাজের জন্য উন্মুক্ত রাখে।

//Example2
function A() {
  console.log("A Start");
  B();
  console.log("A End");
}

function B() {
  console.log("B Start");
  C();
  console.log("B End");
}

function C() {
  console.log("C Start");
  console.log("C End");
}

A();
// A Start
// B Start
// C Start
// C End
// B End
// A

//Vanila....................
async function fetchUserData() {
  console.log("Fetching user...");

  // Show loading state
  document.getElementById("status").innerText = "Loading...";

  // 🔴 STOP everything until data is fetched
  const response = await fetch("https://api.example.com/user");
  const data = await response.json();

  console.log("User fetched:", data);

  // ✅ Update UI only after data is ready
  document.getElementById("status").innerText = `User: ${data.name}`;
}

fetchUserData();
console.log("Other tasks...");  // This runs AFTER fetch


// React....................
import { useState, useEffect } from "react";

function UserComponent() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function fetchUser() {
      const response = await fetch("https://api.example.com/user");
      const data = await response.json();
      setUser(data);
      setLoading(false);
    }

    fetchUser();
  }, []);

  // ✅ Don't render UI until data is ready
  if (loading) return <p>Loading...</p>;

  return <h2>User: {user.name}</h2>;
}

export default UserComponent;


```

#### 28.What are Promises? Explain with an example.

A Promise is an object in JavaScript that represents the eventual completion or failure of an asynchronous operation.
A Promise has three possible states:

- Pending: The initial state where the operation is still in progress.

- Fulfilled: The operation was successful, and the Promise has a resulting value.

- Rejected: The operation failed, and the Promise has a reason for failure.

```javaScript


let myPromise = new Promise((resolve, reject) => {
  let success = true; // Simulate an asynchronous operation result

  if (success) {
    resolve("Operation was successful!");  // Fulfilled state
  } else {
    reject("Something went wrong!");       // Rejected state
  }
});

myPromise
  .then(result => {
    console.log(result); // Output: "Operation was successful!"
  })
  .catch(error => {
    console.log(error);  // If rejected, output: "Something went wrong!"
  });


```

#### 29.What is async/await? How does it work?

async/await is a way to handle asynchronous operations in JavaScript in a simpler and more readable way.

```javaScript
// Simulating an asynchronous operation using a Promise
function fetchData() {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const success = true;
      if (success) {
        resolve("Data fetched successfully!");
      } else {
        reject("Failed to fetch data!");
      }
    }, 2000);
  });
}

// Using async/await to handle the promise
async function fetchDataAsync() {
  try {
    const result = await fetchData(); // Waits until fetchData resolves
    console.log(result); // Output: "Data fetched successfully!"
  } catch (error) {
    console.log(error); // If the promise is rejected, catch the error
  }
}

fetchDataAsync(); // Calling the async function

```

#### 30.What are fetch API and XMLHttpRequest?

The Fetch API is a modern, promise-based way to make HTTP requests in JavaScript. On the other hand XMLHttpRequest is the older way to make HTTP requests in JavaScript

```jsx
fetch('https://jsonplaceholder.typicode.com/posts/1')
  .then((response) => response.json())
  .then((data) => console.log(data))
  .catch((error) => console.error('Error:', error));
```

## 🔹🔹6.Modern JavaScript (ES6+) Features

#### 31.What is destructuring in JavaScript (object and array destructuring)?

Destructuring is a convenient way to extract values from arrays or properties from objects and assign them to variables.

```javascript
//1
//Basic Array Destructuring
const numbers = [1, 2, 3];

// Destructuring assignment
const [a, b, c] = numbers;

console.log(a); // Output: 1
console.log(b); // Output: 2
console.log(c); // Output: 3
//2
//Basic Object Destructuring
const person = {
  name: 'John',
  age: 30,
};

// Destructuring assignment
const { name, age } = person;

console.log(name); // Output: John
console.log(age); // Output: 30
```

#### 32.What is destructuring assignment in nested objects/arrays?

Destructuring assignment allows you to unpack values from nested objects or arrays and assign them to variables in a clean and readable way.

```Javascript
//objects
const user = {
  name: "Alice",
  address: {
    city: "Dhaka",
    zip: 1200
  }
};

const {
  name,
  address: { city, zip }
} = user;

console.log(name); // "Alice"
console.log(city); // "Dhaka"
console.log(zip);  // 1200
//array
const numbers = [1, [2, 3], 4];

const [a, [b, c], d] = numbers;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3
console.log(d); // 4
//mixed
const data = {
  info: ["JavaScript", { level: "advanced" }]
};

const {
  info: [language, { level }]
} = data;

console.log(language); // "JavaScript"
console.log(level);    // "advanced"


```

#### 33.What is the spread operator?Explain it

The spread operator in JavaScript, represented by three dots (...) & expands arrays, objects, or strings into individual elements. It's useful for copying and merging

```javascript
//Expanding Arrays

const numbers = [1, 2, 3];
const newNumbers = [...numbers, 4, 5, 6];
console.log(newNumbers); // Output: [1, 2, 3, 4, 5, 6]

//Combining Arrays

const array1 = [1, 2, 3];
const array2 = [4, 5, 6];
const combinedArray = [...array1, ...array2];
console.log(combinedArray); // Output: [1, 2, 3, 4, 5, 6]

//Copying Arrays
const originalArray = [1, 2, 3];
const copiedArray = [...originalArray];
console.log(copiedArray); // Output: [1, 2, 3]

//Expanding Function Arguments
function sum(a, b, c) {
  return a + b + c;
}
const numbers = [1, 2, 3];
console.log(sum(...numbers)); // Output: 6

// Combining objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const combinedObj = { ...obj1, ...obj2 };
console.log(combinedObj); // Output: { a: 1, b: 2, c: 3, d: 4 }

// Copying an object
const copiedObj = { ...obj1 };
console.log(copiedObj); // Output: { a: 1, b: 2 }
```

#### 34.What is the rest operator ? Explain it.

The rest operator in JavaScript, represented by three dots (...), & allows a function to accept an indefinite number of arguments as an array and destructuring assignments.

```javascript
function sum(...numbers) {
  let total = 0;
  for (let num of numbers) {
    total += num;
  }
  return total;
}

console.log(sum(1, 2, 3)); // Output: 6
console.log(sum(1, 2, 3, 4, 5)); // Output: 15
console.log(sum(10, 20)); // Output: 30
```

#### 35.What are template literals in JavaScript?

Template literals are a way to work with strings in a more flexible and readable way in JavaScript.

```javascript
const name = 'Alice';
const age = 25;

const intro = `My name is ${name} and I am ${age} years old.`;
console.log(intro);
```

#### 36.What is JSON? How to parse and stringify JSON data in JS?

JSON stands for JavaScript Object Notation.It’s a lightweight format for storing and exchanging data, commonly used with APIs

```Javascript
{
  "name": "Alice",
  "age": 25,
  "isStudent": false
}
//const jsonString = '{"name":"Alice","age":25}';

const obj = JSON.parse(jsonString);

console.log(obj.name); // "Alice"

//const user = { name: "Bob", age: 30 };

const jsonText = JSON.stringify(user);

console.log(jsonText); // '{"name":"Bob","age":30}'

```

#### 37.What is a Module in JavaScript? How to export and import modules?

Modules are reusable pieces of code that can be exported from one file and imported into another, helping to organize and encapsulate functionality.

```javascript
// math.js

// Function to add two numbers
export function add(a, b) {
  return a + b;
}

// Function to subtract two numbers
export function subtract(a, b) {
  return a - b;
}
```

## 🔹🔹7.Working with the DOM

#### 38.What is DOM? How to manipulate DOM elements using JavaScript?

The DOM is a tree-like structure representing your HTML document. JavaScript uses it to access and manipulate web page content.

```javascript
const heading = document.getElementById('title');
const items = document.querySelectorAll('.item');
//1
heading.textContent = 'Updated Title';
//2
heading.style.color = 'blue';
//3
const newItem = document.createElement('li');
newItem.textContent = 'New Item';
document.body.appendChild(newItem);
//4
heading.addEventListener('click', () => {
  alert('Heading clicked!');
});
```

#### 39.How do you select elements in the DOM using JavaScript?

Here's a short and clear breakdown of how to select DOM elements in JavaScript:

```javascript
//1.getElementById()
const title = document.getElementById('main-title');
//2.getElementsByClassName()
const items = document.getElementsByClassName('list-item');
//3.getElementsByTagName()
const paragraphs = document.getElementsByTagName('p');
// 4.querySelector()
const button = document.querySelector('.btn');
//5. querySelectorAll()
const allButtons = document.querySelectorAll('.btn');
```

#### 40.What is the difference between getElementById and querySelector ?

1.Selects an element by its ID returns only one element.

2.Selects the first matching element using a CSS selector like class, attribute, ID, tag, etc.

```javascript
const title = document.getElementById('main');
//
const title = document.querySelector('#main'); // same as above but with CSS selector
```

#### 41.How do you add, remove, or modify DOM elements?

```javascript
//add
const newItem = document.createElement('li'); // Create element
newItem.textContent = 'New Item'; // Add text
document.body.appendChild(newItem); // Append to the body (or any container)
//remove
const item = document.getElementById('remove-me');
item.remove(); // Removes the element
//modify
const title = document.getElementById('main-title');
title.textContent = 'Updated Title';
title.innerHTML = '<span>New <strong>Title</strong></span>';
title.style.color = 'red';
title.setAttribute('class', 'highlight');
```

## 🔹🔹8.Events & Event Handling

#### 42.What are event listeners in JavaScript? How to add and remove event listeners.

Event listeners are functions that wait for user interactions and run code in response.

```javascript
const button = document.getElementById('myBtn');

button.addEventListener('click', function () {
  alert('Button was clicked!');
});

//Full add and Remove
<button id="myBtn">Click Me</button>;

const button = document.getElementById('myBtn');

function handleClick() {
  alert('Button clicked!');
}

// Add
button.addEventListener('click', handleClick);

// Remove after 5 seconds
setTimeout(() => {
  button.removeEventListener('click', handleClick);
  alert('Event listener removed!');
}, 5000);
```

#### 43.What is Event Bubbling and Event Capturing?

```javascript
//The event starts at the target element and bubbles up to its ancestors
<div id="parent">
  <button id="child">Click Me</button>
</div>;

document.getElementById('child').addEventListener('click', () => {
  console.log('Child clicked');
});

document.getElementById('parent').addEventListener('click', () => {
  console.log('Parent clicked');
});
// Child clicked
// Parent clicked

//The event goes from the top ancestor down to the target element.
<div id="parent">
  <button id="child">Click Me</button>
</div>;

document.getElementById('parent').addEventListener(
  'click',
  () => {
    console.log('Parent capturing');
  },
  true // capturing mode on
);

document.getElementById('child').addEventListener('click', () => {
  console.log('Child clicked');
});
//  Parent capturing
// Child clicked
```

#### 44.Difference between event.preventDefault() and event.stopPropagation?

```javascript
//event.preventDefault()
// Prevents the browser's default behavior or reloding page when submitting form.
document.querySelector('form').addEventListener('submit', function (e) {
  e.preventDefault(); // Stops the page from reloading
  console.log('Form submitted without reloading!');
});

//event.stopPropagation()
//  Stops the event from bubbling up to parent elements.when you don't want the event to affect any outer elements.
document.getElementById('child').addEventListener('click', function (e) {
  e.stopPropagation(); // Prevents event from reaching parent
  console.log('Child clicked');
});

document.getElementById('parent').addEventListener('click', function () {
  console.log('Parent clicked');
});
```

## 🔹🔹9.Error Handling

#### 45.How does error handling work in JavaScript?

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error('Cannot divide by zero!');
  }
  return a / b;
}

try {
  divide(10, 0);
} catch (err) {
  console.error(err.message); // Output: Cannot divide by zero!
}
```

#### 46.What is the purpose of try, catch, and finally blocks?

The try, catch, and finally blocks in JavaScript are used for error handling

```Javascript
 function divide(a, b) {
  try {
    if (b === 0) {
      throw new Error("You can't divide by zero!");
    }
    console.log("Result:", a / b);
  } catch (err) {
    console.log("Error:", err.message);
  } finally {
    console.log("Division attempt finished.");
  }
}

divide(10, 2); // Result: 5, then "Division attempt finished"
divide(10, 0); // Error: You can't divide by zero!, then "Division attempt finished"


```

## 🔹🔹10.Browser APIs, Storage & Optimization

#### 47.What is the purpose of localStorage, sessionStorage, and cookies?

localStorage: Store data in the browser with no expiration.Stays even after closing the browser.
sessionStorage:Store data for a single session. Cleared when tab or browser is closed.
cookies: Store small pieces of data, often for server communication. Can be set to expire manually.

```javascript
//1
localStorage.setItem('username', 'Alice');
console.log(localStorage.getItem('username')); // "Alice"
//2
sessionStorage.setItem('token', 'abc123');
console.log(sessionStorage.getItem('token')); // "abc123"
//3
document.cookie = 'user=Alice; expires=Fri, 31 Dec 2025 23:59:59 UTC';
console.log(document.cookie); // "user=Alice"
```
