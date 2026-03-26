# Short Response Questions

Answer each question completely but concisely. Use proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or MDN, but do NOT copy and paste definitions verbatim — write answers in your own words.

You can earn up to **6 points per question** (3 points for technical content, 3 points for writing quality).

Before submitting, use a spell checker to ensure your responses are free of grammar and spelling errors.

---

### Question 1: Scope

The following code throws a `ReferenceError` at runtime. Explain **why** this error occurs. Your answer must use the word **scope**.

```js
const calculateFinalPrice = (price, hasCoupon) => {
  const taxMultiplier = 1.1;
  if (hasCoupon) {
    let finalPrice = (price - 5) * taxMultiplier;
  } else {
    let finalPrice = price * taxMultiplier;
  }
  return finalPrice;
};

calculateFinalPrice(50, true);
```

**Your Answer:**
The reason we get a `reference error` is that we are trying to declare a variable using the keyword `let` inside of a block scope. There are two issues with this. Block scopes are already declared; there is no need to use `var`, `let`, or `const`. Our program cannot reach into a block scope to access a declared variable. All variables need to be declared in the global space if we want to grant them full access to our program. Once declared in the global space, they can be referenced in a block scope, but the opposite is not true.

### Question 2: Encapsulation and Private Fields

Explain what **encapsulation** means in object-oriented programming. What does the `#` syntax do in a JavaScript class, and why is it useful?

**Your Answer:**
**Encapsulation** is when we bundle data and methods into one object as opposed to separating data and its functionality by functions. The methods and properties of an object that is encapsulated act as an interface that allow interactions with different parts of the application. `#` is used as a way to privatize our data. A class with `#` means that it will not be able to be modified outside of its class, this helps tremendously because the point of OOP is to ensure our code stays predictable and consistent.

### Question 3: Flexbox vs. CSS Grid

Explain the difference between **Flexbox** and **CSS Grid** and provide an example of a component of a website that would use each.

**Your Answer:**

**CSS grid** is used for features like colors, spacing, typography, and layout. **Flexbox** is used to put items like elements into rows or columns. On Instagram, for example, if your device is wide enough (laptop), when browsing through pictures you might have a column of pictures that is three by three. If you go to the same exact set of pictures on your phone the column changes to a singular row. **CSS grid** on an Instagram page would be the color of the background as you browse through pictures or open up the app.

### Question 4: Async Execution Order

In what order will the numbers be logged when this code runs? List them and explain why they appear in that order.

```js
console.log("1");

const loadRecipe = async (id) => {
  console.log("2");
  const response = await fetch(`https://dummyjson.com/recipes/${id}`);
  const data = await response.json();
  console.log("3");
  return data;
};

loadRecipe(1);
console.log("4");
```

**Your Answer:**

The order will be the following `1` `2` `4` `3`.The `console.log("1")` is printed first since javascript is executed line by line.Then it moves to line **53** and notes that there is a function stored in memory.Then it moves on to line **61** where the function is being called.After that it goes back to line **53** and starts to execute it.Line **54** gets executed first which is why `2` gets printed.Then it awaits for the fetch and when it is done it moves on to line **57** and prints `3`.after all of this it moves on to line **63** and prints `4`
