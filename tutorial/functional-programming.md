# Functional Programming

Functional programming (FP) is powerful and useful style of constructing code, but it has an awkward reputation.  So, let's start with a little story to set the record straight.

## Story Time
### In The Beginning...
If you want to come away with one theme from the history of computer science, it should be *abstraction*.  This is the ability to take something tedious and repetitive, and then generalize it to be much easier to use.  Now, in the 1950s, where our story beings, there are a few things more tedious that programming computers.  At the time, the state-of-the-art was programming with what we refer to today as assembly or machine code.  It required giving the processor literal commands for handling data in memory, one painstaking instruction at a time.

Fortunately, by the end of the decade, the first *high-level* languages were developed.  These are languages that look more like what we're used to today.  A developer is allowed to write in a way that is more human, while a compiler handles writing the more tedious machine code. This mapping of human-friendly symbols to machine code is the first abstraction.  And freeing ourselves from literal instructions is the root of all coding styles.

### Stylistic Siblings
Imperative programming was the first style, because it is more or less a "transliteration" of machine code.  It's very direct and states plainly what steps are needed.  This has its advantages.  The execution tends to be very fast, and it's pretty easy to read and write.  But if you'd like to build more complicated pieces of software, say [the software that runs the Apollo 11 Lunar Module][lunar module], explicitly stating your instructions can quickly become difficult to understand and maintain.  

To move forward, computer scientists needed to change how they thought about code organization.  Functional programming (FP) and object-oriented programming (OOP) are abstractions that answers that challenge.  You can think of them as siblings.  Ideas for both were drawn from the language Lisp, one of those high-level languages from the late 1950s, and those ideas got refined and formalized by the 1970s.  However, OOP has always been the more famous sibling.

OOP had the backing of thought leaders like Alan Kay, who were able to educate the community and demonstrate OOP's commercial application.  OOP's abstraction emphasizes data modeling, so it always seemed more able to be directly mapped onto business logic.  Additionally, OOP's ability to produce modular code allows many developers to simultaneously work on a complex codebase.  It's a very appealing way to handle large, expensive software projects, so it quickly became a part of best practices for professional developers.    

Meanwhile, the evangelists of FP tended to emphasize its roots in advanced mathematics, and just how different its abstraction is.  Simply put, it was never made as approachable as OOP.  And while FP has had an active following for decades in academia, it never made a splashy jump into commercial software...  at least not overtly.

### JavaScript, the Browser Wars, and the Dark Days
With the birth of the World Wide Web in the 1990s, companies competed to build the best browser for viewing it.  This came to be known as the Browser Wars.  Netscape, one such company, hired Brendan Eich to quickly put together a lightweight scripting language for their browser.  This is JavaScript's humble origin story, before going on to become the most widely used computer language in history.  While Eich gave JavaScript the chatty syntax of the (at the time) new and trendy languages, Java and C++, he also gave it the capacity to support FP.  

Unfortunately, JavaScript's FP support went largely unnoticed as the language itself languished in relative disdain for over a decade.  Its performance issues, and tendency to be used poorly, gave it a reputation of being an unserious language.  This was further compounded by Window's triumph in the Browser Wars.  For a time, Internet Explorer had a 90% marketshare.  These are the Dark Days: a time when IE *was* the Web.  The Web was a mere extension of the Windows platform, Web content was almost all static, and Web development stagnated.  

But JavaScript had a renaissance in the mid-aughts, thanks to the release of jQuery and V8.  jQuery created a compatibility layer which made it possible for developers to use a single codebase across all Web browsers.  It also brought new features with just enough FP to relieve developer pain points, while keeping it approachable to an unfamiliar audience.  V8 did the hard work of addressing JavaScript's performance issues by optimizing JavaScript's interpreter.  

Together, these technologies revitalized browser development, server-side development (via NodeJS), and what is possible on the Web.  We made it through the Dark Days.  IE lost marketshare and the Open Web technology stack became a thing.  JavaScript is seen as a more serious, general purpose language.  The language is getting new features and maturing through the release of ES6 and the pending release of ES7.  An important part of this maturation is an increasing friendliness toward FP and asynchronous computation.  And, that's where Fairmont comes in...

### Fairmont - Bringing Out the Best
So, we've reached the end of our story.  This is where history ends and our future, with some help from Fairmont, begins.  We believe encouraging FP style, and combining it with new technologies, is the key to the future of the Open Web.  We've designed Fairmont to coax out JavaScript's FP properties, make them approachable, and ultimately allow you to leverage principles of modern Web design.  As a project, Fairmont is committed to Open Web technology, using only standardized technologies.  Only when we come together to build better tools, can we all reap the benefits.


## Functional Programming is Just Functions!
With the history lesson out of the way, let's get to the heart of the matter, "What is FP?".  Somewhat non-dramatically, it's a coding style that emphasizes functions.  But, it turns out you can do a lot with that.  The style encompasses:

1. functions that return other functions
2. functions that modify other functions
3. functions that run free of any context  

We will talk more about the third later.  For now, let's focus on the first two ideas.  These are called *higher-order* functions.  Remember how we said abstraction is the key to understanding advancements in computer science?  FP is the king of abstraction, and you can leverage it to your advantage.   

Think about it this way.  If OOP focuses on the "Nouns" of programming, then FP focuses on the "Verbs".  However, higher-order functions give us something more.  They are the "Adverbs".  The end result is a rich grammar (both literal and metaphorical) that gives you a lot of power.

Higher-order functions are powerful, but they only work if you have functions to *compose* or use together.  For that reason, FP prefers functions over operators.  For example:

```coffee
temperature = 25

# First with an operator.
isFreezing = temperature <= 0
assert isFreezing == false

# Now, in FP style.
lte = (x, y) -> y <= x
isFreezing = lte 0, temperature
assert isFreezing == false
```

What we did here was replace the *binary operator*, `>=`, with a *function*, `lte`. (Which is, by the way, a function in Fairmont.)  FP's preference for functions comes from a desire to maintain flexibility, which you need when combining functions into more powerful, higher-order ones.  Operators would tend to get in the way because they have a non-functional interface.

In FP, functions and higher-order functions are the *what* we manipulate, but there is a whole set of common operations that describe *how* to manipulate.  In the next sections, we'll talk about these operations. Some are so common, in fact, that Fairmont will have a handy function just to make that FP feature easier to perform.


## Closure and Scope
## lifting
- detaching from context or object
## currying
## map
## reduce
## filter
## recursion

[lunar module]:http://www.vox.com/2015/5/30/8689481/margaret-hamilton-apollo-software
