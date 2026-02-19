![Title](Images/0.png)

# How to Implement Polymorphism Without Inheritance

In recent years, it’s become more common to see cautious opinions about object-oriented programming—especially about using **inheritance**.

Inheritance is a powerful feature for expressing “hierarchical classification of things” and for enabling “polymorphism,” but it’s also often pointed out as a factor that increases coupling and makes changes harder.
If we choose to avoid inheritance, what kinds of techniques can we use instead to achieve flexible design?

In this article, we explore modern, flexible programming approaches that do not rely on inheritance or traditional OOP, presented in a dialogue format with [Gemini](https://gemini.google.com).

## Table of Contents

- [Dialogue with Gemini](#qa)
- [Three Main Approaches](#approaches)
- [Registry Pattern (when product types keep growing)](#registry-pattern)
- [Countermeasures for Function Explosion](#function-explosion)
- [Function Composition (Pipeline)](#pipeline)
- [Railway-Oriented Programming (Result type)](#railway)
- [Immutability (State Management)](#immutability)
- [Functional DI](#functional-di)
- [BlockBreaker Example](#blockbreaker-example)
- Related Articles

<a id="qa"></a>

## Dialogue with Gemini

***

### Programmer.

“I heard that in programming, there aren’t many situations where you **should** use object-oriented inheritance.

If we don’t use inheritance, please tell me how to implement polymorphism in a better way than OOP inheritance. (However, ‘use interfaces’ is not acceptable.)”

***

### Gemini.

The question “How do you achieve polymorphism without inheritance or interfaces?” is sharp, and it symbolizes recent shifts in programming paradigms (moving from OOP toward functional and data-oriented approaches).

In short, you can achieve more flexible, loosely coupled polymorphism by taking either of these approaches:

- **Pass functions (behavior) as data**, or
- **Branch based on the data’s type itself**.

Concretely, here are three major approaches.

<a id="approaches"></a>

#### ---

**1. Duck Typing**

The idea is: **“If it walks like a duck and quacks like a duck, it’s a duck.”**
This is mainly used in dynamically typed languages (Python, Ruby, JavaScript, etc.).

- Mechanism:
  You don’t care about inheritance relationships or interface declarations; you only check whether the object “has that method.”
- Benefit:
  Dependencies between class definitions become zero.

Example (Python):
Dog and Cat are unrelated classes, but since both have `speak()`, they can be treated the same way.

```Python
# Python
class Dog:
    def speak(self):
        return "ワン!"

class Cat:
    def speak(self):
        return "ニャー"

# Common processing function
# No type declaration (interface, etc.) is required here
# Works as long as the object has speak()
def make_it_speak(animal):
    print(animal.speak())

dog = Dog()
cat = Cat()

make_it_speak(dog) # Output: ワン!
make_it_speak(cat) # Output: ニャー
```

#### ---

**2. Higher-Order Functions / Callbacks (Functional Approach)**

This is the functional programming approach.
Rather than passing “objects that have methods,” you pass **the function itself (behavior)**.
This is the purest form of the Strategy pattern, and it’s frequently used in languages like Java and C# via lambdas.

- Mechanism:
  The caller accepts anything that is “a function that takes certain arguments and returns a certain result.”
- Benefit:
  You don’t even need to create classes. To switch logic, you simply pass a different function.

**Example (JavaScript / TypeScript-like pseudocode):**

```JavaScript
// JavaScript

// Common logic (calculator)
// Receives “calculation logic (a function)” as an argument
function calculate(a, b, operation) {
    return operation(a, b);
}

// Define concrete behaviors as functions
const add = (x, y) => x + y;
const multiply = (x, y) => x * y;

// Achieve polymorphism
console.log(calculate(5, 3, add));      // 8  (behaves as addition)
console.log(calculate(5, 3, multiply)); // 15 (behaves as multiplication)
```

With this method, you don’t need excessive type definitions (inheritance or interfaces) like “Addition class” or “Multiplication class.”

**3. Discriminated Unions / Tagged Unions**

This is a mainstream approach in modern statically typed languages such as Rust, TypeScript, Swift, and Elm (also called a “sum type”).

- Mechanism:
  You enumerate “all possible variants” in advance, then branch logic based on the tag (discriminant).
- Benefit:
  Unlike inheritance (an “open” relationship that anyone can extend), this becomes a “closed” relationship (only the enumerated variants), which guarantees no unexpected types and provides very high safety.

Example (TypeScript):
Instead of interfaces, use `type` (type aliases) and a union type.

```TypeScript
// TypeScript

// Type definitions (just data structures)
type Circle = { kind: "circle", radius: number };
type Square = { kind: "square", side: number };

// The core of polymorphism (it is one of these)
type Shape = Circle | Square;

// Function to compute area
function getArea(shape: Shape) {
    // Branch by checking kind (tag)
    switch (shape.kind) {
        case "circle":
            return Math.PI * shape.radius ** 2;
        case "square":
            return shape.side ** 2;
    }
}
```

This approach switches behavior via **pattern matching**, rather than digging into an inheritance tree.

**Summary: Polymorphism without inheritance/interfaces**

| Technique | High-level idea | When it fits |
| :---- | :---- | :---- |
| **Duck typing** | “If the method exists, OK.” | Dynamic languages; when flexibility is the top priority. |
| **Higher-order functions** | “Pass functions themselves.” | Swappable logic, event handlers, Strategy pattern. |
| **Union types** | “Enumerate possible variants and branch.” | State transitions, domain modeling, when strong type safety is needed. |

The opinion “You rarely should use inheritance” is often based on experience that these **function composition** and **data-oriented** approaches can yield systems that are simpler and more change-resilient than complex inheritance hierarchies.

If you tell me your current environment (language), I can also provide more concrete code examples. How would you like to proceed?

***

### Programmer.

For example, suppose there is an order system for products. Assume product types will continue to increase.

In that case, how should we implement an “order processing function” that handles dozens of product types—each with different data structures and different ordering rules, and more types will keep being added—*without using OOP*, in a way that is more maintainable than OOP?

***

### Gemini.

Under the conditions “product types keep increasing indefinitely” and “data structures and rules vary widely,” adopting the previous approach “3. Discriminated Unions (a giant switch)” will **break down**.

Because every time a product is added, you must change the main order-processing switch, which violates the maintenance principle of the Open-Closed Principle (add functionality without modifying existing code).

In this case, the best answer is a functional approach that combines the **Registry Pattern** and **module decomposition**.

Let’s design an architecture that avoids inheritance and improves maintainability compared to classic OOP.

#### ---

**Design policy: make it plugin-based**

Imagine the order system core as “just a frame (framework),” and each product’s logic as a detachable “plugin (module).”

Instead of inheritance (a base class), we use **a dictionary/map of functions (handlers)**.

#### **1. Handling data structures (payloads)**

Because each product has different data structures, we drop fixed class definitions. Instead, we accept flexible structures (JSON objects or maps) and validate them inside each product’s logic.

```TypeScript
// TypeScript

// Order data image (JSON)
// Split into a common header and a per-product free-form part (details)
type OrderRequest = {
    productId: string; // "book_001", "car_002" etc.
    productType: string; // "BOOK", "CAR", "FOOD"
    userId: string;
    quantity: number;
    details: any; // This differs by product, so keep flexible (any/unknown)
};
```

#### **2. Isolate each product’s logic as a “module”**

Split by product into separate files. This becomes the “class substitute,” but it’s simply a collection of functions—no inheritance.

**File: handlers/book.ts (book logic)**

```TypeScript
// TypeScript

// Book-specific validation
const validate = (details) => {
    if (!details.isbn) throw new Error("ISBNが必要です");
    return true;
};

// Pricing for books (maybe special shipping rules)
const calculatePrice = (quantity, details) => {
    return 1000 * quantity;
};

// Save to DB (to book-specific table/document)
const save = (db, order) => {
    console.log("書籍テーブルに保存:", order);
};

// Export as a bundle
export const bookHandler = { validate, calculatePrice, save };
```

**File: handlers/car.ts (car logic)**

```TypeScript
// TypeScript

// Cars have totally different structure and rules
const validate = (details) => {
    if (!details.color) throw new Error("色指定が必要です");
    if (!details.options) throw new Error("オプション選択が必要です");
    return true;
};

const calculatePrice = (quantity, details) => {
    // Complex calculation depending on options
    return 3000000 + (details.options.length * 50000);
};

const save = (db, order) => {
    console.log("車両受注テーブルに保存:", order);
};

export const carHandler = { validate, calculatePrice, save };
```

#### **3. Create a “registry (dictionary)”**

<a id="registry-pattern"></a>

This is the core of polymorphism. Bind a string (product type) to processing (a handler).

**File: registry.ts**

```TypeScript
// TypeScript

import { bookHandler } from './handlers/book';
import { carHandler } from './handlers/car';

// A dictionary where you can retrieve a bundle of functions by a string key
const handlerRegistry = {
    "BOOK": bookHandler,
    "CAR": carHandler,
    // When products increase, only add here
    // "FOOD": foodHandler
};

// Function to get a handler
export const getHandler = (type) => {
    const handler = handlerRegistry[type];
    if (!handler) throw new Error(`未対応の商品タイプです: ${type}`);
    return handler;
};
```

#### **4. Main order processing (core engine that does not need changes)**

Even if products grow to 100 types, this function **does not need to be rewritten at all**.

**File: main.ts**

```TypeScript
// TypeScript

import { getHandler } from './registry';

function processOrder(order) {
    // 1. Retrieve “strategy” from the registry
    // Get a bundle of functions dynamically without interface definitions
    const handler = getHandler(order.productType);

    try {
        // 2. Product-specific validation
        handler.validate(order.details);

        // 3. Product-specific pricing
        const price = handler.calculatePrice(order.quantity, order.details);

        // 4. Save
        handler.save(databaseConnection, { ...order, finalPrice: price });

        console.log("受注成功");

    } catch (e) {
        console.error("受注エラー:", e.message);
    }
}
```

#### ---

**Why is this more maintainable than OOP inheritance?**

This design (module-based Strategy pattern) has clear benefits that avoid inheritance hell.

1. **Isolation of impact**
   - With OOP inheritance, changing a base class (e.g., `BaseOrder`) affects all subclasses (`Book`, `Car`, `Food`…), exploding test scope.
   - Here, no matter how much you change functions in `car.ts`, it is structurally impossible to break `book.ts` or `main.ts`.
2. **File-level division (avoids Git conflicts)**
   - People responsible for Product A and Product B modify different files. Code rarely conflicts except for registering in `registry.ts`.
3. **Flexibility through composition**
   - If “Book” and “CD” share similar logic, just create a shared function like `commonCalc.ts` and call it from each handler.
   - You’re not constrained by an inheritance tree (single parent); you can import and combine what you need (Composition).
4. **Easier testing**
   - `calculatePrice` in `car.ts` is basically a “pure function.” No DB and no object state are required, so unit tests become extremely simple.

### **Conclusion**

For requirements like “types keep increasing” and “structures differ,” building type hierarchies with inheritance is often weaker than the approach of **registering handlers in a dictionary and dispatching by key (data-driven)**. It tends to be far more change-resilient and readable.

Next you might wonder: “What’s the best way to handle common processing (like consumption tax calculation) in this design?” Would you like an explanation?

***

### Programmer.

In that case, the number of functions will likely grow. Are there best practices to handle the complexity of “too many functions”?

***

### Gemini.

You’re exactly right. As you advance this approach (functional + module decomposition), you run into another problem: **Function Explosion**—hundreds of files/functions that become hard to manage.

<a id="function-explosion"></a>

However, functional programming has best practices that organize large numbers of functions and can even **reduce total code volume**.

Here are four strategies to tame “too many functions.”

#### ---

**1. “Code generation” with higher-order functions**

When you have many similar operations, rather than hand-writing each function, define a **“function factory”** (a function that creates functions) and mass-produce the logic.

For example, writing separate functions like “check if price is at least 1000 yen” and “check if price is at least 5000 yen” is wasteful.

**Approach:**

```JavaScript
// JavaScript

// Common logic generator (higher-order function)
// Takes a threshold and an error message, returns a “validation function”.
const createMinPriceValidator = (threshold) => {
    return (details) => {
        if (details.price < threshold) {
            throw new Error(`価格は${threshold}円以上である必要があります`);
        }
    };
};

// Defining specific functions is just passing configuration values
// Even with 100 variations, it’s one line each
const validateBookPrice = createMinPriceValidator(1000);
const validateCarPrice = createMinPriceValidator(500000);
const validateLuxuryWatch = createMinPriceValidator(100000);
```

This way, even if you have many products with similar logic, the effective amount of code doesn’t grow.

<a id="pipeline"></a>

### **2. Function composition (Composition / Pipeline)**

Instead of writing one huge function, build complex processing by **combining small, generic functions** like LEGO blocks.

Even if product logic seems complex, when decomposed it often becomes a combination of smaller parts like “required checks,” “inventory checks,” and “pricing.”

**Approach:**

```JavaScript
// JavaScript

// Small generic parts (reusable across all products)
const checkRequired = (field) => (data) => { if (!data[field]) throw new Error("不足"); };
const checkPositive = (field) => (data) => { if (data[field] < 0) throw new Error("負の値"); };

// Pipeline function (executes validators in sequence)
const composeValidators = (...validators) => (data) => {
    validators.forEach(v => v(data));
};

// Product-specific definitions become “lists of parts”
// Instead of writing new logic, you “compose” existing logic
export const bookValidator = composeValidators(
    checkRequired("isbn"),
    checkRequired("author"),
    checkPositive("price")
);

export const carValidator = composeValidators(
    checkRequired("model"),
    checkRequired("color")
);
```

With this, when products are added you don’t need to write “new logic”; you just define the “combination.”

![Inverse of a Function](Images/1.png)

### **3. Colocation and directory structure (cohesion)**

When functions increase, the biggest issue is “not knowing where things are.”
To prevent that, split folders by features (feature-based), and follow the rule: **“everything related to a product stays inside that product’s folder.”**

**Bad example (layer-based splitting):**

```
/validators
  - book.ts
  - car.ts
/calculators
  - book.ts
  - car.ts
```

In this structure, every time the book spec changes you must hop across multiple folders.

**Good example (domain-based splitting / colocation):**

```
/products
  /book
    - index.ts (public API)
    - validation.ts (internal logic)
    - calculation.ts (internal logic)
    - specific-utils.ts (book-only helpers)
  /car
    - index.ts
    ...
```

Even if there are 10 functions related to “Book,” as long as they are encapsulated inside the `/book` folder, system-wide complexity doesn’t grow. From the outside, you only see a single entry point like `bookHandler`.

### **4. Configuration over Code**

If differences are not really “logic” (formulas/branches) but merely coefficients/constants, then you shouldn’t create functions at all.
Reduce functions and control behavior with data (configuration files or master data in DB).

**Approach:**

```JavaScript
// JavaScript

// Define as configuration data instead of functions
const productConfig = {
    "BOOK": { minPrice: 1000, taxRate: 0.1, requiresShipping: true },
    "CAR":  { minPrice: 500000, taxRate: 0.1, requiresShipping: false },
};

// One generic function can handle all products
const genericValidate = (productType, details) => {
    const config = productConfig[productType];
    if (details.price < config.minPrice) { ... }
};
```

By constantly asking “Do we really need code (functions)? Isn’t this just configuration?” you can dramatically reduce the total number of functions.

#### ---

**Summary**

Best practices to counter “too many functions” are:

1. Use **higher-order functions** to “generate” similar functions rather than “implement” them.
2. Use **function composition** to create variations by combining small parts.
3. Enforce **colocation** so related functions are encapsulated inside folders.
4. When logic isn’t truly different, push it into **configuration data**.

With this design, even if products increase to 100 types, the code stays like an **organized toolbox**, not a “messy hoarder house.”

Among these, **2. function composition (pipeline processing)** can describe complex business logic surprisingly cleanly. Would you like to see a concrete example (code)?

***

### Programmer.

Yes, please.

***

### Gemini.

Understood. Here is a concrete example of using **function composition (pipeline processing)** to neatly organize complex order logic.

Think of a **factory conveyor belt**:
Data flows along the belt (pipeline), and small robots (functions) perform operations in order—“inspection,” “installing parts,” “painting,” etc.

#### ---

**Scenario: order calculation for a custom PC**

A custom PC has complex rules:

1. There is a base price
2. Add option fees like memory/SSD
3. If it’s a campaign period, apply a discount
4. Calculate shipping by weight
5. Finally apply consumption tax

If you write this as a “giant class method” with inheritance, it becomes spaghetti; with composition it becomes this.

#### **1. Create small parts (functions)**

First, create “pure functions” for each operation. These can be reused for other products.

```JavaScript
// JavaScript

// A. Basic checks (validation)
const validateBase = (order) => {
    if (!order.basePrice || order.basePrice < 0) {
        throw new Error("基本価格が不正です");
    }
    return order; // pass data to the next step
};

// B. Add option costs
const addOptionsCost = (order) => {
    // If there is an options array, sum their prices and add to price
    const optionsTotal = order.options
        ? order.options.reduce((sum, opt) => sum + opt.price, 0)
        : 0;

    return { ...order, price: order.price + optionsTotal };
};

// C. Apply discount (10% OFF during campaign)
const applyDiscount = (order) => {
    if (order.isCampaign) {
        return { ...order, price: order.price * 0.9 };
    }
    return order;
};

// D. Add consumption tax
const addTax = (order) => {
    return { ...order, price: Math.floor(order.price * 1.1) };
};
```

#### **2. Prepare the “glue” (pipeline function)**

This executes functions from left to right (bucket brigade).
(Many libraries provide this, but rolling your own is also just one line.)

```JavaScript
// JavaScript

// Takes functions a, b, c... and executes a(x) -> b(a(x)) -> c(...) for input x
const pipe = (...functions) => (input) => functions.reduce((acc, fn) => fn(acc), input);
```

#### **3. “Assemble” the logic**

This is the highlight.
You define “custom PC calculation logic” not by writing new logic, but by listing parts.

```JavaScript
// JavaScript

// Calculation pipeline for a custom PC
const processCustomPCOrder = pipe(
    validateBase,      // 1. inspection
    addOptionsCost,    // 2. add options
    applyDiscount,     // 3. discount
    addTax             // 4. tax
);

// Reference: for “books”, option addition is unnecessary; just compose differently
const processBookOrder = pipe(
    validateBase,
    applyDiscount,     // book skips option calculation
    addTax
);
```

#### **4. Run it**

```JavaScript
// JavaScript

// Input data
const orderData = {
    basePrice: 100000,
    price: 100000, // initial value for calculation
    options: [{ name: "Memory 32GB", price: 20000 }, { name: "SSD 1TB", price: 15000 }],
    isCampaign: true
};

// Execute
const result = processCustomPCOrder(orderData);

console.log(result.price);
// Process:
// 1. Base: 100,000
// 2. Add Options(+35,000): 135,000
// 3. Discount(x0.9): 121,500
// 4. Tax(x1.1): 133,650
// Output: 133650
```

#### ---

**Overwhelming benefits of this style**

1. “Specs” are visible as “code”
   Look at the definition of `processCustomPCOrder`.
   Functions are listed in the exact order of the Japanese spec: “validate, add options, discount, tax.” The cognitive load for readers is extremely low.
2. Easy debugging (you can see intermediate values)
   If results are off, insert a `console.log` in the pipeline and you immediately see where the data went wrong.

```JavaScript
   // JavaScript
   const debugPipe = pipe(
       addOptionsCost,
       (x) => { console.log("オプション後:", x); return x; }, // peek
       applyDiscount
   );
```

3. Easy testing
   You don’t need “one big test for the entire custom PC.”
   It’s enough to write “a test for `addOptionsCost` only” and “a test for `addTax` only.” If parts are correct, the composed whole is logically correct.

### **Further challenge: error handling**

This pipeline is strongest on the “happy path,” but raises a question:
**“When an error occurs mid-way (e.g., out of stock), how do we safely stop processing?”**

Here, instead of exceptions (try-catch), functional programming commonly uses a more refined pattern called **Railway Oriented Programming**, to handle errors.

May I explain how to incorporate “operations that may fail” into a pipeline?

***

### Programmer.

Yes, please.

***

### Gemini.

Here is an explanation of **Railway Oriented Programming**.

It’s a beautiful functional design pattern for very smart error handling.

<a id="railway"></a>

### **Concept: two rails**

We tend to imagine program flow as “one road,” but instead, imagine **two parallel rails**:

1. **Green rail (Success)**: the success path
2. **Red rail (Failure)**: the error path

Data flows on one of these rails.
Functions act like “switch points.”

- If things go well, you continue on the green rail.
- If a failure occurs, the point switches and you move onto the **red rail (error route)**.
- **Once you’re on the red rail, all subsequent “calculation steps” are skipped, and you go straight to the end.**

This avoids nested try-catch hell.

#### ---

**Implementation: how does this look in code?**

Let’s implement it in JavaScript/TypeScript.
First, create a box (Result type) that represents either “success” or “failure.”

#### **1. Define the Result type (container)**

Data is carried inside this box; you don’t carry it “naked.”

```TypeScript
// TypeScript

// Type representing success or failure
type Result = {
    success: boolean;
    value?: any;  // data on success
    error?: string; // error message on failure
};

// Helper functions (shortcuts to create boxes)
const Success = (data): Result => ({ success: true, value: data });
const Failure = (msg): Result => ({ success: false, error: msg });
```

#### **2. The “magic glue” that connects rails**

This is the most important part.
Create a wrapper that converts an ordinary function (input → output) into a **Result-aware function** (a station on the rails).

```JavaScript
// JavaScript

// Convert function fn to a “railway-compatible” function
const toRailway = (fn) => {
    return (inputResult) => {
        // 1. If already failed (red rail)
        if (!inputResult.success) {
            // Do nothing; pass the error forward (skip)
            return inputResult;
        }

        // 2. If still successful (green rail)
        try {
            // Execute the function
            const nextValue = fn(inputResult.value);
            // On success, put new value on green rail
            return Success(nextValue);
        } catch (e) {
            // On exception, switch to red rail!
            return Failure(e.message);
        }
    };
};
```

Thanks to `toRailway`, each function no longer needs to worry about whether the previous step succeeded.

#### **3. Define logic (keep contents simple)**

Each function is written as a simple operation. You can even reduce explicit error-check `if`s.

```JavaScript
// JavaScript

// Inventory check (throw error if insufficient)
const checkStock = (order) => {
    if (order.quantity > 100) throw new Error("在庫不足です");
    return order;
};

// Pricing
const calcPrice = (order) => {
    return { ...order, price: order.quantity * 1000 };
};

// Apply coupon (error if invalid)
const applyCoupon = (order) => {
    if (order.couponCode === "EXPIRED") throw new Error("期限切れクーポンです");
    return order;
};
```

#### **4. Build the pipeline (lay the tracks)**

Combine `pipe` and `toRailway` to build a safe line.

```JavaScript
// JavaScript

// Pipeline function (repeated)
const pipe = (...functions) => (input) => functions.reduce((acc, fn) => fn(acc), input);

// Safe order process
// Wrap all functions with toRailway to make them “railway compatible”
const safeProcessOrder = pipe(
    toRailway(checkStock),    // may fail
    toRailway(calcPrice),     // safe
    toRailway(applyCoupon)    // may fail
);
```

#### **5. Results**

```JavaScript
// JavaScript

// Case A: success
const orderA = Success({ quantity: 5, couponCode: "VALID" });
const resultA = safeProcessOrder(orderA);
console.log(resultA);
// -> { success: true, value: { price: 5000, ... } } (finishes on green rail)

// Case B: error mid-way (out of stock)
const orderB = Success({ quantity: 999, couponCode: "VALID" });
const resultB = safeProcessOrder(orderB);
console.log(resultB);
// -> { success: false, error: "Out of stock." }
// Because it moved to the red rail at stock check, later calcPrice etc. are not executed!

// Case C: error later (expired coupon)
const orderC = Success({ quantity: 5, couponCode: "EXPIRED" });
const resultC = safeProcessOrder(orderC);
console.log(resultC);
// -> { success: false, error: "Expired coupon." }
// Price calculation ran, but coupon step switched to red rail
```

#### ---

**What’s great about this pattern**

1. try-catch disappears
   There is no noisy try-catch inside the main flow; you see only the logic flow.
2. Safety is guaranteed
   Once an error occurs, subsequent steps are automatically skipped. This prevents bugs where you keep calculating after an error and corrupt data.
3. Centralized error handling
   The caller checks `if (result.success)` once at the end, then displays/logs errors as needed.

### **Conclusion**

Even without OOP inheritance, combining:

1. **Data structures (types)**
2. **Function composition (pipelines)**
3. **Railway-oriented error handling**

lets you build systems that are **highly extensible (easy to add products), readable (specs are visible), and robust (strong against errors)**.

---

So far we’ve covered organizing logic (behavior) quite comprehensively.
But we haven’t yet touched on managing the **data itself (state)** that these functions operate on.

Functional programming often recommends “don’t rewrite variables (immutability),” but why, and how do you update state without mutation?
May I continue?

***

### Programmer.

Yes, please.

***

### Gemini.

<a id="immutability"></a>

Why shouldn’t you rewrite (mutate) data?
Because it eliminates side effects and makes it possible to “rewind time.”
In classic OOP (especially older styles), rewriting object state was normal. But this often becomes a breeding ground for bugs.

It helps to think of the difference between a **whiteboard** and a **flipbook animation**.

#### ---

**1. Why is mutation dangerous?**

#### **Traditional approach (mutable = whiteboard)**

Think of an object as a whiteboard.
Function A writes on it, and then Function B writes on it.

```JavaScript
// JavaScript

// Dangerous code
const order = { id: 1, total: 1000 };

function addTax(o) {
    o.total = o.total * 1.1; // directly mutating!
}

addTax(order);
console.log(order.total); // now 1100
```

This seems fine, but what if somewhere else in the system someone is referencing this `order` object?
Chaos: “The number changed without my knowledge!”
That’s a **side effect**.
In large systems, tracking who mutated what and when becomes impossible.

#### **Functional approach (immutable = flipbook)**

Treat data as a “page of a flipbook.”
Instead of modifying page 1, you create a new “page 2” with slight changes.
Past pages (data) remain forever unchanged. That is **immutability**.

#### ---

**2. How do you update without rewriting?**

In JavaScript/TypeScript, the standard way is the spread syntax (`...`).
You can instantly create a new object that “copies the original, then overwrites only part of it.”

```JavaScript
// JavaScript

// Original data (immutable)
const orderV1 = { id: 1, total: 1000, items: ["book"] };

// Update (create new data)
const orderV2 = {
    ...orderV1,       // expand/copy everything from orderV1
    total: 1100,      // overwrite total
    updatedAt: "Now"  // add a new property
};

console.log(orderV1.total); // 1000 (unchanged! safe!)
console.log(orderV2.total); // 1100 (new world)
```

This way, other processes using `orderV1` are unaffected.

#### **Is performance OK? (structural sharing)**

You might worry “Won’t copying every time be slow?”
In practice, note that JS/TS spread is basically a shallow copy; it does **not** automatically guarantee structural sharing like persistent data structures.
In the example above, the top-level object is new, but nested objects/arrays are shared by reference. This means unchanged parts can be reused, but deep updates require explicit copying.
If you update large nested structures frequently, consider libraries like Immer or persistent data structures (Immutable.js, etc.).

#### ---

**3. The biggest benefit of immutability: time travel**

The biggest advantage is: **past states are fully preserved**.

For example, in the “custom PC ordering system,” suppose the user says: “Actually, I don’t want to add the SSD.”

With mutation:
You must write “reverse logic” (subtract SSD price, remove from array, …), which is bug-prone.

With immutability:
Just return to the “pre-calculation data (`orderV1`)”.
Since all history remains, implementing Ctrl+Z (Undo) becomes as simple as “load the previous value.”

```JavaScript
// JavaScript

// Keeping history in an array gives you Undo/Redo
const history = [orderV1, orderV2, orderV3];

// To undo
const currentOrder = history[1]; // just go back to V2
```

#### ---

**Overall summary: an architecture without OOP inheritance**

Putting everything together, you can see the big picture of a modern, robust application without inheritance.

1. **Data (Model)**
   - Not classes; just type definitions (JSON-like structures)
   - Make it **immutable**; updates create new data
2. **Logic (Service/Domain)**
   - Not methods; independent pure functions
   - Combine them in **pipelines**
   - Handle errors with **railway-oriented programming**
3. **Polymorphism**
   - Not inheritance; switch via **maps (registries) or tagged unions**

This eliminates:

- “I changed the base class and everything broke,”
- “data changed at some point without anyone knowing,”
- and makes writing tests dramatically easier.

---

Now we have strong alternatives for handling **logic** and **data** without relying on inheritance.

The last remaining challenge is how to connect this clean world to the inevitable **side effects** such as “database persistence” and “external API calls” (the infrastructure layer).

Here, using a functional version of **Dependency Injection (DI)** makes development much easier, because tests don’t need a “real DB.”
Shall we explain “how to connect to the outside world” to close this topic?

***

### Programmer.

Yes, please.

***

### Gemini.

<a id="functional-di"></a>

Let’s explain the last piece: **how to deal with the infrastructure layer (side effects)**, i.e., **Dependency Injection (DI) in functional programming**.

How do we connect the “beautiful world of pure functions” without polluting it with the “messy real world (DBs/APIs)?”

The answer is simple: **Pass the side-effecting capability as an argument**.

#### ---

**1. Problem: direct calls kill testing**

The worst thing you can do is import and use a DB client directly inside business logic.

**Bad example (tight coupling):**

```JavaScript
// JavaScript

import { db } from './database-client'; // depends on external system

export const saveOrder = async (order) => {
    // What if this errors? You can't test without the DB running!
    await db.query("INSERT INTO orders ...", order);
};
```

This forces you to start a real database for every unit test, making tests slow and fragile.

#### ---

**2. Solution: functional DI**

In OOP you inject dependencies via a constructor. In FP, you often use **higher-order functions (currying)**.

Rewrite code so it receives “the function that saves to DB” as an argument.

**Step 1: extract infrastructure (DB access) as functions**

```JavaScript
// JavaScript

// Production save
const saveToPostgres = async (order) => {
    await db.query("INSERT INTO ...", order);
    console.log("Postgresに保存しました");
};

// Test save (do nothing or save to memory)
const saveToMock = async (order) => {
    console.log("テスト用: 保存したふりをしました");
    return true; // always succeed
};
```

Step 2: make the logic receive “the save function”
This is where the “function factory” helps.

```JavaScript
// JavaScript

// createOrderProcessor receives a “save capability (saveFn)”,
// and returns an “order processing function”.
const createOrderProcessor = (saveFn) => {
    return async (order) => {
        // 1. Business logic (calculations, etc.)
        // ... (pipeline processing, etc.) ...

        // 2. Save at the end
        // Here, the logic does not know or care whether saveFn is a real DB or a test stub
        await saveFn(order);
    };
};
```

#### ---

**3. Wiring (composition in main)**

At application startup (main), decide **which parts to use**.

**Production:**

```JavaScript
// JavaScript

// Inject production DB function
const processOrder = createOrderProcessor(saveToPostgres);

// Execute
processOrder({ id: 1, item: "PC" });
// -> saved to Postgres
```

**Test:**

```JavaScript
// JavaScript

// Inject mock function
const processOrderTest = createOrderProcessor(saveToMock);

// Execute
processOrderTest({ id: 1, item: "PC" });
// -> runs without DB! fast!
```

This cleanly separates **what to do (business logic)** and **how to persist (infrastructure details)**.

#### ---

**4. Big picture: Onion / Hexagonal architecture**

Pushing this approach leads to a system structured like an onion:

- **Core:** domain models (data types) and pure business logic.
  - No external dependencies (DB, HTTP, framework).
  - Most important, easiest to test, least frequently changed.
- **Shell:** adapters (infrastructure).
  - DB operations, API calls, UI rendering, etc.
  - This layer does the “dirty work.”

Key rule:
Dependency arrows always point **from outside to inside**.
The core logic does not know the outer layer, while the outer layer uses the core.

#### ---

**Grand summary: a roadmap for avoiding inheritance**

A complete recipe to “build a maintainable, change-resilient system without using OOP inheritance” is:

| OOP (inheritance) concept | Functional / data-oriented alternative | Benefit |
| :---- | :---- | :---- |
| **Class** | **Type/Struct + modules** | Separate data and behavior; simple. |
| **Inheritance** | **Composition + delegation** | No ripple from base class; compose only what you need. |
| **Polymorphism** | **Tagged unions / Map** | Type-safe branching; clearer. |
| **Methods** | **Pipelines** | Flow reads like a spec. |
| **Exceptions** | **Result type / Railway-oriented** | Avoid missed errors; escape try-catch hell. |
| **Mutable state** | **Immutability** | Eliminate “data changed somewhere” bugs. |
| **DI container** | **Higher-order functions (currying)** | Testability without special frameworks. |

### **Finally**

You may have thought “avoiding inheritance is impossible,” but in modern development (React, Vue, Go, Rust, recent TypeScript, etc.), the **function-composition and data-oriented approach is becoming mainstream**.

Inheritance can still help in some stable areas for classification and reuse, but in domains where business logic changes frequently, inheritance hierarchies often increase change cost and blast radius.
A safe stance is: choose Composition first, and use inheritance only where responsibilities are stable.

Instead of classifying by “what things are (objects),” assemble by “what they do (functions).”
This change in viewpoint is the key to building systems that remain maintainable over the long term.

If you’d like, I can also help with concrete first steps such as “how should the directory structure look when implementing this architecture?”

***

### Programmer.

<a id="blockbreaker-example"></a>

The following program (HTML/JavaScript) is an object-oriented “Block Breaker game” implementation.
Based on what we discussed, please create `BlockBreaker.Functional.html` by changing only the JavaScript part to a non-OOP style.

However:
- Do not change the behavior as a “Block Breaker game.”
- It must work completely as a “Block Breaker game.”

**BlockBreaker.OOP.html**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Block Breaker Game</title>
    <style>* { padding: 0; margin: 0; } canvas { background: #eee; display: block; margin: 0 auto; }</style>
</head>
<body>

<canvas id="canvas" width="480" height="320"></canvas>

<script>
class Utility {
    static isBetween(value, minimum, maximum) {
        return minimum <= value && value <= maximum
    }

    static some2D(array2D, exists) {
        return array2D.some(array => array.some(exists))
    }

    static filter2D(array2D, selector) {
        return array2D.flat().filter(selector)
    }
}

class Vector2 {
    constructor(x, y) {
        this.x = x
        this.y = y
    }

    plus(vector) {
        return new Vector2(this.x + vector.x, this.y + vector.y)
    }

    plusEqual(vector) {
        this.x += vector.x
        this.y += vector.y
    }

    clone() {
        return new Vector2(this.x, this.y)
    }
}

class Circle {
    constructor(position, radius) {
        this.position = position
        this.radius   = radius
    }
}

class Rectangle {
    get rightBottom() { return this.position.plus(this.size) }

    constructor(position, size) {
        this.position = position
        this.size     = size
    }

    isOn(position) {
        const rightBottom = this.rightBottom
        return Utility.isBetween(position.x, this.position.x, rightBottom.x) &&
               Utility.isBetween(position.y, this.position.y, rightBottom.y)
    }
}

class Canvas {
    get size() { return new Vector2(this.canvas.width, this.canvas.height) }
    get offset() { return new Vector2(this.canvas.offsetLeft, this.canvas.offsetTop) }

    constructor(canvasId) {
        this.canvas  = document.getElementById(canvasId)
        this.context = this.canvas.getContext('2d')
        this.onDraw  = (canvas) => {}

        this.draw()
    }

    stop() {
        clearInterval(this.timerId)
    }

    fillCircle(circle, color) {
        this.context.beginPath()
        this.context.arc(circle.position.x, circle.position.y, circle.radius, 0, Math.PI * 2, false)
        this.context.fillStyle = color
        this.context.fill()
        this.context.closePath()
    }

    fillRectangle(rectangle, color) {
        this.context.beginPath()
        this.context.rect(rectangle.position.x, rectangle.position.y, rectangle.size.x, rectangle.size.y)
        this.context.fillStyle = color
        this.context.fill()
        this.context.closePath()
    }

    fillText(position, text, color, font) {
        this.context.font      = font
        this.context.fillStyle = color
        this.context.fillText(text, position.x, position.y)
    }

    draw() {
        this.clear()
        this.onDraw(this)
        requestAnimationFrame(() => this.draw())
    }

    clear() {
        this.context.clearRect(0, 0, this.canvas.width, this.canvas.height)
    }
}

class Paddle {
    constructor(position, size, color) {
        this.originalPosition = position
        this.position         = position
        this.size             = size
        this.color            = color
        this.rightPressed     =
        this.leftPressed      = false
    }

    draw(canvas) {
        canvas.fillRectangle(new Rectangle(new Vector2(this.position, canvas.size.y - this.size.y), this.size), this.color)
        this.moveStep(canvas)
    }

    isOn(position) {
        return Utility.isBetween(position.x, this.position, this.position + this.size.x)
    }

    reset() {
        this.position = this.originalPosition
    }

    moveStep(canvas) {
        const stepSize = 7

        if (this.rightPressed) {
            this.position += stepSize
            if (this.position + this.size.x > canvas.size.x)
                this.position = canvas.size.x - this.size.x
        } else if (this.leftPressed) {
            this.position -= stepSize
            if (this.position < 0)
                this.position = 0
        }
    }
}

class Brick {
    constructor(position, status) {
        this.position = position
        this.status   = status
    }
}

class BrickSet {
    get brickCount() { return this.rowCount * this.columnCount }

    constructor(canvas) {
        this.rowCount     =  3
        this.columnCount  =  8
        this.padding      = 10

        const margin      = 30
        this.brickOffset  = new Vector2(margin, margin)

        const brickHeight = 20
        const brickWidth  = (canvas.size.x - margin * 2 - this.padding * (this.columnCount - 1)) / this.columnCount
        this.brickSize    = new Vector2(brickWidth, brickHeight)

        this.initializeBricks()
    }

    detectCollision(ballPosition) {
        let exists = brick => {
            if (brick.status && new Rectangle(brick.position, this.brickSize).isOn(ballPosition)) {
                brick.status = false
                return true
            }
            return false
        }
        return Utility.some2D(this.bricks, exists)
    }

    draw(canvas) {
        const color  = "#0095DD"
        const bricks = Utility.filter2D(this.bricks, brick => brick.status)
        bricks.forEach(brick => canvas.fillRectangle(new Rectangle(brick.position, this.brickSize), color))
    }

    initializeBricks() {
        this.bricks = []
        for (let x = 0; x < this.columnCount; x++) {
            this.bricks[x] = []
            for (let y = 0; y < this.rowCount; y++)
                this.bricks[x][y] = new Brick(this.getBrickPosition(new Vector2(x, y)), true)
        }
    }

    getBrickPosition(position) {
        return this.brickOffset.plus(new Vector2((this.brickSize.x + this.padding) * position.x,
                                                 (this.brickSize.y + this.padding) * position.y))
    }
}

const gameStatus = Object.freeze({
    normal:  { value:  0 },
    scored:  { value:  1 },
    over  :  { value: -1 }
})

class Ball {
    constructor(position, velocity, color) {
        const radius          = 10
        this.originalPosition = position.clone()
        this.position         = position
        this.radius           = radius
        this.originalVelocity = velocity.clone()
        this.velocity         = velocity
        this.color            = color
    }

    detectCollision(canvas, paddle, brickSet) {
        if (!Utility.isBetween(this.position.x + this.velocity.x, this.radius, canvas.size.x - this.radius))
            this.velocity.x = -this.velocity.x

        if (this.position.y + this.velocity.y < this.radius) {
            this.velocity.y = -this.velocity.y
        } else if (brickSet.detectCollision(this.position)) {
            this.velocity.y = -this.velocity.y
            return gameStatus.scored
        } else if (this.position.y + this.velocity.y > canvas.size.y - this.radius) {
            if (paddle.isOn(this.position))
                this.velocity.y = -this.velocity.y
            else
                return gameStatus.over
        }
        return gameStatus.normal
    }

    reset() {
        this.position = this.originalPosition
        this.velocity = this.originalVelocity
    }

    draw(canvas) {
        canvas.fillCircle(new Circle(this.position, this.radius), this.color)
        this.moveStep()
    }

    moveStep() {
        this.position.plusEqual(this.velocity)
    }
}

class Game {
    get scoreText() {
        return `Score: ${this.score}`
    }

    constructor() {
        const liveCount = 3
        this.lives      = liveCount
        this.score      = 0
    }

    run() {
        this.createCanvas()

        const color   = "#0095DD"
        this.createBall  (color)
        this.createPaddle(color)
        this.brickSet = new BrickSet(this.canvas)
    }

    pressRight(on) {
        this.paddle.rightPressed = on
    }

    pressLeft(on) {
        this.paddle.leftPressed = on
    }

    createCanvas() {
        this.canvas        = new Canvas('canvas')
        this.canvas.onDraw = (canvas) => this.draw(canvas)
    }

    createBall(color) {
        const velocitySize = 5
        const velocity     = new Vector2(velocitySize, -velocitySize)
        this.ball          = new Ball(new Vector2(canvas.width / 2, canvas.height - 30), velocity, color)
    }

    createPaddle(color) {
        const paddleHeight = 10
        const paddleWidth  = 75
        this.paddle = new Paddle((canvas.width - paddleWidth) / 2, new Vector2(paddleWidth, paddleHeight), color)
    }

    reset() {
        this.paddle.reset()
        this.ball  .reset()
    }

    draw(canvas) {
        switch (this.ball.detectCollision(canvas, this.paddle, this.brickSet).value) {
            case gameStatus.scored.value:
                this.countUpScore()
                break
            case gameStatus.over  .value:
                this.countDownLives()
                break
            default:
                break
        }
        this.drawAll(canvas)
    }

    countUpScore() {
        this.score++
        if (this.score == this.brickSet.brickCount)
            this.gameWin()
    }

    countDownLives() {
        this.lives--
        if (!this.lives)
            this.gameOver()
        else
            this.reset()
    }

    drawAll(canvas) {
        this.ball    .draw(canvas)
        this.paddle  .draw(canvas)
        this.brickSet.draw(canvas)
        this.drawScore    (canvas)
        this.drawLives    (canvas)
    }

    drawScore(canvas) {
        this.fillText(canvas, 8, this.scoreText)
    }

    drawLives(canvas) {
        this.fillText(canvas, canvas.size.x - 65, `Lives: ${this.lives}`)
    }

    fillText(canvas, x, text) {
        const y     = 20
        const color = '#0095DD'
        const font  = '16px Arial'
        canvas.fillText(new Vector2(x, y), text, color, font)
    }

    gameOver() {
        const message = 'GAME OVER'
        this.showMessage(message)
    }

    gameWin() {
        const message = 'YOU WIN, CONGRATS!'
        this.showMessage(message)
    }

    showMessage(message) {
        alert(`${message} - ${this.scoreText}`)
        document.location.reload()
        this.canvas.stop()
    }
}

class Program {
    main() {
        this.game = new Game()
        this.initilizeHandlers()
        this.game.run()
    }

    initilizeHandlers() {
        document.addEventListener('keydown'  , e => this.onKeyDown  (e), false)
        document.addEventListener('keyup'    , e => this.onKeyUp    (e), false)
        document.addEventListener("mousemove", e => this.onMouseMove(e), false)
    }

    onKeyDown(e) {
        if      (e.key == "Right" || e.key == "ArrowRight")
            this.game.pressRight(true)
        else if (e.key == "Left"  || e.key == "ArrowLeft" )
            this.game.pressLeft(true)
    }

    onKeyUp(e) {
        if      (e.key == "Right" || e.key == "ArrowRight")
            this.game.pressRight(false)
        else if (e.key == "Left"  || e.key == "ArrowLeft" )
            this.game.pressLeft(false)
    }

    onMouseMove(e) {
        const relativeX = e.clientX - this.game.canvas.offset.x
        if (Utility.isBetween(relativeX, 0, this.game.canvas.size.x))
            this.game.paddle.position = relativeX - this.game.paddle.size.x / 2
    }
}

window.onload = () => new Program().main()
</script>

</body>
</html>
```

In this object-oriented implementation, the following class structure is formed:

```mermaid
classDiagram
    class Program {
        -game: Game
        +main()
        +initilizeHandlers()
        +onKeyDown(e)
        +onKeyUp(e)
        +onMouseMove(e)
    }

    class Game {
        -canvas: Canvas
        -ball: Ball
        -paddle: Paddle
        -brickSet: BrickSet
        -lives: number
        -score: number
        +run()
        +pressRight(on)
        +pressLeft(on)
        +draw(canvas)
        +gameOver()
        +gameWin()
    }

    class Canvas {
        -canvas: HTMLCanvasElement
        -context: CanvasRenderingContext2D
        -onDraw: Function
        +fillCircle(circle, color)
        +fillRectangle(rectangle, color)
        +fillText(position, text, color, font)
        +draw()
        +clear()
    }

    class Ball {
        -position: Vector2
        -velocity: Vector2
        -radius: number
        -color: string
        +detectCollision(canvas, paddle, brickSet)
        +reset()
        +draw(canvas)
        +moveStep()
    }

    class Paddle {
        -position: number
        -size: Vector2
        -color: string
        -rightPressed: boolean
        -leftPressed: boolean
        +draw(canvas)
        +isOn(position)
        +reset()
        +moveStep(canvas)
    }

    class BrickSet {
        -bricks: Brick[][]
        -rowCount: number
        -columnCount: number
        -brickSize: Vector2
        +detectCollision(ballPosition)
        +draw(canvas)
        +initializeBricks()
    }

    class Brick {
        -position: Vector2
        -status: boolean
    }

    class Vector2 {
        +x: number
        +y: number
        +plus(vector): Vector2
        +plusEqual(vector)
        +clone(): Vector2
    }

    class Rectangle {
        -position: Vector2
        -size: Vector2
        +isOn(position): boolean
    }

    class Circle {
        -position: Vector2
        -radius: number
    }

    class Utility {
        +isBetween(value, min, max): boolean
        +some2D(array2D, exists): boolean
        +filter2D(array2D, selector): Array
    }

    Program --> Game
    Game --> Canvas
    Game --> Ball
    Game --> Paddle
    Game --> BrickSet
    BrickSet --> Brick
    Ball --> Vector2
    Ball --> Circle
    Paddle --> Vector2
    Paddle --> Rectangle
    BrickSet --> Vector2
    Brick --> Vector2
    Rectangle --> Vector2
    Circle --> Vector2
```

[Reference] [2D breakout game using pure JavaScript - Game development | MDN (mozilla.org)](https://developer.mozilla.org/ja/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript)

![Block Breaker Game](Images/2.png)

***

### Gemini.

I refactored the provided “Block Breaker” code based on our discussion (functional programming, data-oriented design, immutable state management).

**Key changes:**

1. **Removed classes:** Deleted all `class` definitions. Instead, use simple objects (data structures) and functions.
2. **Separated state:** Manage all game state (ball position, score, brick layout, etc.) as one large state object (`state`).
3. **Made updates pure:** Created an `update(state)` function that receives the old state and returns a new state (no side effects).
4. **Separated rendering:** `draw(ctx, state)` focuses only on rendering the given state.
5. **Isolated side effects:** Side effects like `alert` and `document.location.reload` are limited to the main loop control (`runGame`).

Below is the code that keeps behavior the same while modernizing the architecture.

**BlockBreaker.Functional.html**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Block Breaker Game</title>
    <style>* { padding: 0; margin: 0; } canvas { background: #eee; display: block; margin: 0 auto; }</style>
</head>
<body>

<canvas id="canvas" width="480" height="320"></canvas>

<script>
// ============================================================================
// Functional Block Breaker
//  - Separate “data (state)” and “functions (behavior)” without classes/inheritance
//  - State is plain objects; updates return copied state (immutable style)
//  - Rendering/input are side effects; keep game logic as pure functions as much as possible
// ============================================================================

// Small utility functions (split the original OOP Utility into a set of functions)
const isBetween = (value, minimum, maximum) => minimum <= value && value <= maximum
const some2D = (array2D, exists) => array2D.some(array => array.some(exists))
const filter2D = (array2D, selector) => array2D.flat().filter(selector)

// Represent data structures as plain objects, not classes
const vec2 = (x, y) => ({ x, y })
const plus = (a, b) => vec2(a.x + b.x, a.y + b.y)
const cloneVec2 = v => vec2(v.x, v.y)

// Shapes hold data only (no methods)
const circle = (position, radius) => ({ position, radius })
const rectangle = (position, size) => ({ position, size })
const rectRightBottom = rect => plus(rect.position, rect.size)
const rectIsOn = (rect, position) => {
    const rightBottom = rectRightBottom(rect)
    return isBetween(position.x, rect.position.x, rightBottom.x) &&
           isBetween(position.y, rect.position.y, rightBottom.y)
}

// Canvas is the side-effect boundary; replace the OOP Canvas class with a set of functions
const createCanvas = (canvasId) => {
    const canvas  = document.getElementById(canvasId)
    const context = canvas.getContext('2d')

    // Provide size/offset as functions (don’t expose mutable state directly)
    const size = () => vec2(canvas.width, canvas.height)
    const offset = () => vec2(canvas.offsetLeft, canvas.offsetTop)

    const fillCircle = (c, color) => {
        context.beginPath()
        context.arc(c.position.x, c.position.y, c.radius, 0, Math.PI * 2, false)
        context.fillStyle = color
        context.fill()
        context.closePath()
    }

    const fillRectangle = (r, color) => {
        context.beginPath()
        context.rect(r.position.x, r.position.y, r.size.x, r.size.y)
        context.fillStyle = color
        context.fill()
        context.closePath()
    }

    const fillText = (position, text, color, font) => {
        context.font      = font
        context.fillStyle = color
        context.fillText(text, position.x, position.y)
    }

    const clear = () => context.clearRect(0, 0, canvas.width, canvas.height)

    return { canvas, size, offset, fillCircle, fillRectangle, fillText, clear }
}

// Enumerate state (branch by values, not class inheritance)
const gameStatus = Object.freeze({
    normal:  { value:  0 },
    scored:  { value:  1 },
    over  :  { value: -1 }
})

// “Factory functions”: replacements for class constructors
const createPaddle = (position, size, color) => ({
    originalPosition: position,
    position,
    size,
    color,
    rightPressed: false,
    leftPressed: false
})

const createBall = (position, velocity, color) => ({
    originalPosition: cloneVec2(position),
    position,
    radius: 10,
    originalVelocity: cloneVec2(velocity),
    velocity,
    color
})

const createBrick = (position, status) => ({ position, status })

// Brick set is also “data” + “factory function”
const createBrickSet = (canvas) => {
    const rowCount    = 3
    const columnCount = 8
    const padding     = 10

    const margin      = 30
    const brickOffset = vec2(margin, margin)

    const brickHeight = 20
    const brickWidth  = (canvas.size().x - margin * 2 - padding * (columnCount - 1)) / columnCount
    const brickSize   = vec2(brickWidth, brickHeight)

    const getBrickPosition = (position) =>
        plus(brickOffset, vec2((brickSize.x + padding) * position.x, (brickSize.y + padding) * position.y))

    const bricks = []
    for (let x = 0; x < columnCount; x++) {
        bricks[x] = []
        for (let y = 0; y < rowCount; y++)
            bricks[x][y] = createBrick(getBrickPosition(vec2(x, y)), true)
    }

    return { rowCount, columnCount, padding, brickOffset, brickSize, bricks }
}

// Make collision detection a pure function (input → output)
// Return a new brickSet when a brick breaks (don’t mutate the original)
const detectBrickCollision = (brickSet, ballPosition) => {
    let hit = false
    const newBricks = brickSet.bricks.map((column, x) =>
        column.map((brick, y) => {
            if (hit || !brick.status) return brick
            const isHit = rectIsOn(rectangle(brick.position, brickSet.brickSize), ballPosition)
            if (isHit) {
                hit = true
                return { ...brick, status: false }
            }
            return brick
        })
    )

    return { hit, brickSet: { ...brickSet, bricks: newBricks } }
}

// Ball collision detection also just returns the next state
const detectBallCollision = (state, canvas) => {
    const { ball, paddle, brickSet } = state
    let velocity = ball.velocity
    let status   = gameStatus.normal
    let nextBrickSet = brickSet

    if (!isBetween(ball.position.x + velocity.x, ball.radius, canvas.size().x - ball.radius))
        velocity = vec2(-velocity.x, velocity.y)

    if (ball.position.y + velocity.y < ball.radius) {
        velocity = vec2(velocity.x, -velocity.y)
    } else {
        const brickResult = detectBrickCollision(brickSet, ball.position)
        if (brickResult.hit) {
            velocity = vec2(velocity.x, -velocity.y)
            status = gameStatus.scored
            nextBrickSet = brickResult.brickSet
        } else if (ball.position.y + velocity.y > canvas.size().y - ball.radius) {
            if (isBetween(ball.position.x, paddle.position, paddle.position + paddle.size.x))
                velocity = vec2(velocity.x, -velocity.y)
            else
                status = gameStatus.over
        }
    }

    return {
        status,
        state: {
            ...state,
            ball: { ...ball, velocity },
            brickSet: nextBrickSet
        }
    }
}

// Pure function to compute next paddle position from input state (right/left)
const movePaddle = (paddle, canvas) => {
    const stepSize = 7
    let position = paddle.position

    if (paddle.rightPressed) {
        position += stepSize
        if (position + paddle.size.x > canvas.size().x)
            position = canvas.size().x - paddle.size.x
    } else if (paddle.leftPressed) {
        position -= stepSize
        if (position < 0)
            position = 0
    }

    return { ...paddle, position }
}

// Move the ball (computed from position and velocity only)
const moveBall = (ball) => ({
    ...ball,
    position: plus(ball.position, ball.velocity)
})

// Reset also returns “new state” only
const resetPaddle = (paddle) => ({ ...paddle, position: paddle.originalPosition })
const resetBall = (ball) => ({
    ...ball,
    position: ball.originalPosition,
    velocity: ball.originalVelocity
})

// Rendering is a side effect; pass state into drawing functions
const drawPaddle = (canvas, paddle) =>
    canvas.fillRectangle(rectangle(vec2(paddle.position, canvas.size().y - paddle.size.y), paddle.size), paddle.color)

const drawBall = (canvas, ball) =>
    canvas.fillCircle(circle(ball.position, ball.radius), ball.color)

const drawBricks = (canvas, brickSet) => {
    const color  = "#0095DD"
    const bricks = filter2D(brickSet.bricks, brick => brick.status)
    bricks.forEach(brick => canvas.fillRectangle(rectangle(brick.position, brickSet.brickSize), color))
}

const drawScore = (canvas, score) => {
    const position = vec2(8, 20)
    canvas.fillText(position, `Score: ${score}`, '#0095DD', '16px Arial')
}

const drawLives = (canvas, lives) => {
    const position = vec2(canvas.size().x - 65, 20)
    canvas.fillText(position, `Lives: ${lives}`, '#0095DD', '16px Arial')
}

// Showing messages is a side effect (kept out of pure functions)
const showMessage = (message, scoreText, stop) => {
    alert(`${message} - ${scoreText}`)
    document.location.reload()
    stop()
}

// Main update: compute one frame of state transition
// Equivalent to the OOP version’s Game.draw(), but without this
const updateGame = (state, canvas, stop) => {
    const collision = detectBallCollision(state, canvas)
    let nextState = collision.state

    if (collision.status.value === gameStatus.scored.value) {
        const score = nextState.score + 1
        nextState = { ...nextState, score }
        if (score === nextState.brickSet.rowCount * nextState.brickSet.columnCount)
            showMessage('YOU WIN, CONGRATS!', `Score: ${score}`, stop)
    } else if (collision.status.value === gameStatus.over.value) {
        const lives = nextState.lives - 1
        if (!lives)
            showMessage('GAME OVER', `Score: ${nextState.score}`, stop)
        else
            nextState = {
                ...nextState,
                lives,
                paddle: resetPaddle(nextState.paddle),
                ball: resetBall(nextState.ball)
            }
    }

    // Do all rendering at the end (state is already finalized)
    canvas.clear()
    drawBall(canvas, nextState.ball)
    drawPaddle(canvas, nextState.paddle)
    drawBricks(canvas, nextState.brickSet)
    drawScore(canvas, nextState.score)
    drawLives(canvas, nextState.lives)

    return {
        ...nextState,
        ball: moveBall(nextState.ball),
        paddle: movePaddle(nextState.paddle, canvas)
    }
}

// Initialize state (one-time factory instead of constructor)
const initializeGameState = (canvas) => {
    const color = "#0095DD"
    const velocitySize = 5
    const velocity = vec2(velocitySize, -velocitySize)

    const ball = createBall(vec2(canvas.canvas.width / 2, canvas.canvas.height - 30), velocity, color)
    const paddleHeight = 10
    const paddleWidth  = 75
    const paddle = createPaddle((canvas.canvas.width - paddleWidth) / 2, vec2(paddleWidth, paddleHeight), color)

    return {
        lives: 3,
        score: 0,
        ball,
        paddle,
        brickSet: createBrickSet(canvas)
    }
}

// Input events replace state by creating a new state with the diff
// stateRef is a minimal mutable box to bridge the render loop and events
const bindHandlers = (stateRef, canvas) => {
    document.addEventListener('keydown', e => {
        if (e.key === "Right" || e.key === "ArrowRight")
            stateRef.state = { ...stateRef.state, paddle: { ...stateRef.state.paddle, rightPressed: true } }
        else if (e.key === "Left" || e.key === "ArrowLeft")
            stateRef.state = { ...stateRef.state, paddle: { ...stateRef.state.paddle, leftPressed: true } }
    }, false)

    document.addEventListener('keyup', e => {
        if (e.key === "Right" || e.key === "ArrowRight")
            stateRef.state = { ...stateRef.state, paddle: { ...stateRef.state.paddle, rightPressed: false } }
        else if (e.key === "Left" || e.key === "ArrowLeft")
            stateRef.state = { ...stateRef.state, paddle: { ...stateRef.state.paddle, leftPressed: false } }
    }, false)

    document.addEventListener("mousemove", e => {
        const relativeX = e.clientX - canvas.offset().x
        if (isBetween(relativeX, 0, canvas.size().x))
            stateRef.state = {
                ...stateRef.state,
                paddle: { ...stateRef.state.paddle, position: relativeX - stateRef.state.paddle.size.x / 2 }
            }
    }, false)
}

// Startup wiring (just compose dependencies)
const run = () => {
    const canvas = createCanvas('canvas')
    const stateRef = { state: initializeGameState(canvas) }

    let animationId = null
    const stop = () => {
        if (animationId !== null)
            cancelAnimationFrame(animationId)
    }

    bindHandlers(stateRef, canvas)

    // Per-frame update: “compute next state → replace state”
    const loop = () => {
        stateRef.state = updateGame(stateRef.state, canvas, stop)
        animationId = requestAnimationFrame(loop)
    }

    loop()
}

window.onload = () => run()
</script>

</body>
</html>
```

## Related Articles

- []()
