# Debate: "Is Object-Oriented Programming Still Necessary in Modern Development?"

![Debate: "Is Object-Oriented Programming Still Necessary in Modern Development?"](Images/infographics.en.png)

---

## 1. Opening Statements

**Pro-OOP:**
Today's debate topic is [Object-Oriented Programming (OOP)](https://en.wikipedia.org/wiki/Object-oriented_programming)—the paradigm that, for many years, has reigned as the "king" of software development.
When you think about it, OOP has sat at the very core of our design thinking as a seemingly absolute guideline for building complex systems.

**Anti-OOP:**
Right.
But that throne may not be eternal.
In recent years, challengers like [Functional Programming (FP)](https://en.wikipedia.org/wiki/Functional_programming) and [Data-Oriented Design (DOD)](https://en.wikipedia.org/wiki/Data-oriented_design) have gained attention, and more people are asking whether OOP is truly optimal for modern challenges—multi-core CPUs, massive distributed systems, and so on.

**Pro-OOP:**
Exactly. So the central question today is:
Can OOP still remain a leading actor in modern software development?
I want to argue that—especially when combined with [Domain-Driven Design (DDD)](https://en.wikipedia.org/wiki/Domain-driven_design)—OOP remains one of the most powerful tools we have.

**Anti-OOP:**
I'll take the opposite stance.
In many situations, OOP principles have become a constraint rather than a help, and it's time to look seriously at better alternatives.

---

## 2. The Strengths of OOP: Affinity with Human Thought and Large-Scale Development

**Pro-OOP:**
Got it.
Let me start from my side. I'm aware of the criticisms of OOP, but I don't think its practical value—especially in large-scale, business-heavy systems—has faded at all.
Its biggest strength is its deep affinity with how humans naturally think.
When we talk about business, we usually describe things like "a customer adds an item to a cart" or "a manager approves a report"—a subject-and-verb structure.

**Anti-OOP:**
Sure.

**Pro-OOP:**
That low translation cost matters a lot, especially when domain experts and developers work together.
It forms the foundation of what DDD calls a ubiquitous language—where the words used in conversations become class and method names in code.

And DDD itself is, arguably, one of the strongest methodologies we have for managing complex business logic.
The tactical heart of DDD—concepts like entities and aggregates—embodies OOP's very idea of encapsulating data and the behavior that operates on it into a single object.
That's how business-rule consistency can be strongly protected inside an object's boundary.

Finally, consider large-team development.
Imagine hundreds of people touching the same codebase…

**Anti-OOP:**
Yeah.

**Pro-OOP:**
Encapsulation works like a border that clearly separates responsibilities between teams.
It protects your code from unintended side effects and helps prevent the system from degrading into a massive spaghetti mess.

I'm not claiming OOP is the only right answer.
But it remains one of the most refined approaches for modeling a complex real world and preserving order. That's my view.

---

## 3. Critiques of OOP: Historical Misunderstandings and a Hardware Mismatch

**Anti-OOP:**
That's a very clear argument.
I agree that OOP was the default choice for a long time—but I believe that era is over.

First, let's untangle a historical misunderstanding.
What many people call "OOP" today is the class-and-inheritance-centric style popularized by C++ and Java.
But that differs from [Alan Kay](https://en.wikipedia.org/wiki/Alan_Kay)'s original vision—more dynamic, centered on independent objects sending messages to each other.

And it's precisely this class-based OOP that led to the famous jab:
"You wanted a banana but what you got was a gorilla holding the banana and the entire jungle." - [Joe Armstrong](https://en.wikipedia.org/wiki/Joe_Armstrong_(programmer))
How many times have we suffered from unintended behavior and hidden state just because we inherited a huge base class? I can still remember those painful experiences.
Ironically, Alan Kay's original ideals resemble modern [microservices architecture](https://en.wikipedia.org/wiki/Microservices) in some ways.

**Pro-OOP:**
That's an interesting point.

**Anti-OOP:**
A deeper issue is the mismatch with modern hardware.
CPUs have become dramatically faster over the last couple of decades, but memory hasn't kept up.
CPU caches try to bridge that gap, yet OOP-style abstraction often triggers pointer chasing—related data scattered all over memory.
The CPU ends up waiting on data and fails to utilize its performance.

By contrast, Data-Oriented Design (DOD)—commonly used in areas like game development—structures data so it's laid out cleanly in memory, like an "array of structs" approach.
That can dramatically improve cache efficiency and make [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)-style parallelism easier.
In performance-critical domains, the difference can be orders of magnitude.

And finally, concurrency.
At the heart of OOP often lies shared mutable state—arguably the root of many evils.

**Pro-OOP:**
Hmm.

**Anti-OOP:**
In a world where multi-core is the norm, this becomes fertile ground for race conditions, deadlocks, and other nasty bugs.
FP's immutability and pure functions aim to remove side effects from the design itself.
That makes it possible to write fundamentally safer concurrent code without complicated mechanisms like locks.
And that aligns well with today's demand for cloud-native, stateless design.

---

## 4. How to Realize DDD: Objects vs. Functions

**Pro-OOP:**
I see. The hardware mismatch and concurrency concerns are fair.
But bringing the discussion back to DDD, OOP still seems tightly connected.

For example, in DDD an aggregate is a boundary that protects business invariants, right?
An "Order" aggregate must preserve consistency—total price, inventory constraints—when adding line items or canceling.

How do you naturally implement this idea of a "responsible boundary" without the object model that encapsulates state and behavior?

**Anti-OOP:**
That's exactly the point.
My view is that this is becoming an outdated assumption.
As Scott Wlaschin's well-known book "[Domain Modeling Made Functional](https://www.amazon.com/Domain-Modeling-Made-Functional-Domain-Driven/dp/1680502549/)" shows, DDD concepts can be expressed very well in functional languages like [F#](https://en.wikipedia.org/wiki/F_Sharp_(programming_language)).

In fact, defining state transitions as pure functions—taking "current state data" and returning "new state data"—often makes business rules clearer and eliminates worries about side effects.
"Add an item to an order" becomes a function like `add_item(current_order, new_item)`, which always returns a new order value. The original data is never mutated.

**Pro-OOP:**
But doesn't that assume all domain logic can be expressed as simple data transformations?
Consider a long-lived contract entity: its state evolves over time, and it changes behavior in response to many external events.
Wouldn't a stateful object be more intuitive for managing that kind of lifecycle?

**Anti-OOP:**
Good point—and that's where patterns like event sourcing pair extremely well with functional approaches.
Instead of directly mutating an object's state, you record a sequence of events: contract created, clause modified, signed, and so on.
The current state can always be reconstructed by replaying those events.

Since the logic that handles each event can be written as pure functions, testing is easier, and tracing system behavior becomes much simpler.
And [Eric Evans](https://www.amazon.com/stores/Eric-Evans/author/B001KDCO2I)—the creator of DDD—has increasingly emphasized reactive design that focuses less on internal object state and more on the messages/events exchanged between objects.
To me, that suggests a shift in center-of-gravity away from traditional OOP.

---

## 5. The Extensibility Dilemma: The Expression Problem

**Pro-OOP:**
I'd interpret that as an evolution of OOP rather than abandoning the core.
Let's look at this from another angle.
A classic dilemma in software design—the so-called expression problem—shows up here.
In short: it's easy to add new kinds of data, but hard to add new kinds of operations (or vice versa).

**Anti-OOP:**
Exactly.
OOP is good at adding new data types—i.e., new classes.
It's easy to add `Circle` or `Square` under a `Shape` interface.

But if you want to add a new operation like `Rotate`, you often need to touch all existing classes.
Functional approaches flip the trade-off: it's easy to add a new operation (a new function), but adding a new data type can force you to update many existing functions.

In modern applications centered on data analysis and transformation, isn't it far more common to add new operations than new data types?

**Pro-OOP:**
I think polymorphism and the [Open/Closed Principle](https://en.wikipedia.org/wiki/Open%E2%80%93closed_principle)—one of the [SOLID principles](https://en.wikipedia.org/wiki/SOLID)—provide an elegant answer.
You can add new behavior without modifying existing code by introducing a new class.

For example, with the [Visitor pattern](https://en.wikipedia.org/wiki/Visitor_pattern), you can create a `Rotator` that encapsulates the `Rotate` operation and apply it to `Shape` objects.
The existing `Shape` classes remain unchanged.
When logic is cohesive within responsibility-focused classes, the overall structure can be more stable and easier to reason about than a functional approach where logic may be spread across many functions.

**Anti-OOP:**
It's beautiful in theory, but in practice that pattern often increases complexity.
How many indirection layers and how much boilerplate do you need to implement Visitor?

Honestly, if you look at real-world frontend development, the trend is obvious.
React's class components—dominant a few years ago—introduced a lot of complexity: tricky `this` binding, wrapper hell, and so on.
Now they've largely been replaced by simpler, more composable function components and Hooks.
That's a clear break from the OOP-style model.

---

## 6. Paradigm Shifts and the Future of Software Design

**Pro-OOP:**
But that's a specific domain—the frontend.
Isn't the story different on the server side, especially where large-scale business logic is central?

**Anti-OOP:**
Not necessarily.
Even Java—once an OOP fortress—has introduced features like records (data-oriented) and sealed classes (often discussed in the context of modeling algebraic-data-type-like patterns).
That's language designers themselves acknowledging that treating data as data matters, rather than forcing everything into "objects."
The paradigm shift is happening at the language level—strong evidence.

**Pro-OOP:**
Fair enough; I agree that trend is real.
But I see it not as replacement, rather as hybridization.
Java hasn't abandoned OOP—it's strengthening it by incorporating good ideas from data-oriented and functional styles.

As your materials suggest, OOP-style modeling remains very effective for high-level architecture: defining service boundaries and major business-domain concepts.
Meanwhile, inside a service, FP's purity and DOD-style performance can shine for concrete data processing and algorithms.

In other words, developers shouldn't cling to a single paradigm.
They should adopt a pragmatic multi-paradigm approach: OOP at the macro level, FP/DOD at the micro level—choosing the best tool for the problem.
OOP still provides the most important structural backbone in that toolbox.

**Anti-OOP:**
I like the "toolbox" metaphor.
But we should face the fact that OOP is no longer at the center.
Where performance is paramount, DOD gets chosen.
Where concurrency and safety matter, FP gets chosen.
Where cloud-native scalability is required, stateless functions get chosen.

The domains where OOP is the optimal answer are shrinking.
Something once believed to be a cure-all is now just one prescription for certain symptoms.
Even domain complexity—the last stronghold—can increasingly be handled more safely and more clearly with functional approaches, as many argue.

**Pro-OOP:**
I fully agree that OOP is no longer the only paradigm.
But its principles—especially through DDD—still offer strong macro-level design power: structuring complex business domains and forming a shared language for teams.

Modern development is fundamentally about building a robust macro-architecture backbone with OOP, and then "adding flesh" with high-performance micro-implementations via FP and data-oriented design.
OOP hasn't stepped down from the leading role so much as matured into a higher-order role—like a director or producer.

**Anti-OOP:**
I acknowledge some of its usefulness in capturing large-scale structure and its historical significance.
But its core notions—mutable state, complex inheritance hierarchies—still diverge from the fundamental demands of modern software, where performance, concurrency, and distributed computing are primary constraints.

FP and DOD aren't just extra tools.
They shift the center of design from stateful objects to data transformation processes—an evolution better aligned with modern hardware and problem domains.
The future is not object-oriented but data-oriented. That's my conclusion.

**Pro-OOP:**
What this debate makes clear is that software design has moved beyond a single dogma.
Developers need more advanced, more mature judgment: deeply understanding each paradigm's essential strengths and weaknesses, and applying the best approach flexibly according to context.

**Anti-OOP:**
Exactly.
This discussion continues to evolve actively, and there's no shortage of themes left to explore.
It's not about which side is "right," but about how to use each approach wisely.
That exploration may be what makes modern software development so interesting.

---

[^joe-Armstrong]: "You wanted a banana but what you got was a gorilla holding the banana and the entire jungle." — [Joe Armstrong](https://en.wikipedia.org/wiki/Joe_Armstrong_(programmer))
