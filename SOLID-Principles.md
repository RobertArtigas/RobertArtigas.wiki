<!-- # SOLID Principles -->
## With Common Anti-Patterns and Violations

**SOLID** is an acronym for five foundational principles of software design. These principles help engineers write code that is easier to understand, maintain, extend, and evolve over time. While commonly associated with **object-oriented design**, the underlying ideas apply broadly across modern software systems.

SOLID was popularized by **Robert C. Martin**, with the acronym coined by **Michael Feathers**.

---

## Why SOLID Matters

SOLID principles help teams:
- Reduce the cost and risk of change
- Improve readability and maintainability
- Increase testability and reuse
- Avoid brittle, tightly coupled systems

Violations of SOLID often feel productive in the short term—but create exponential cost over time.

---

## S — Single Responsibility Principle (SRP)

**A class or module should have one reason to change.**

### Good Practice
- One clear responsibility per class or module
- Changes in requirements affect minimal code
- Responsibilities that change for different reasons are separated

### Common Anti-Patterns
- **God Object**: One class does too much
- **Utility Dump**: Unrelated methods grouped together
- **Mixed Concerns**: Business logic, persistence, and UI combined

### Typical Violations
- Adding “just one more feature” to an already complex class
- Using static helper classes as a shortcut for design

---

## O — Open/Closed Principle (OCP)

**Software entities should be open for extension, but closed for modification.**

### Good Practice
- New behavior added through extension
- Existing code remains stable and trusted
- Behavior configured rather than hardcoded

### Common Anti-Patterns
- **Shotgun Surgery**: Small change requires edits in many files
- **If-Else Chains**: Logic branches grow endlessly
- **Hard-Coded Rules**: Behavior fixed into conditionals

### Typical Violations
- Modifying core logic for every new feature
- Copy-pasting code to “extend” behavior

---

## L — Liskov Substitution Principle (LSP)

**Subtypes must be substitutable for their base types without breaking correctness.**

### Good Practice
- Subclasses honor parent contracts
- Behavior remains consistent and predictable
- Inheritance reflects true “is-a” relationships

### Common Anti-Patterns
- **Broken Inheritance**: Subclass overrides behavior incorrectly
- **Refused Bequest**: Subclass ignores parent behavior
- **Type Checking**: Code checks types instead of trusting polymorphism

### Typical Violations
- Throwing unexpected exceptions in subclasses
- Changing method preconditions or postconditions

---

## I — Interface Segregation Principle (ISP)

**Clients should not depend on interfaces they do not use.**

### Good Practice
- Small, focused interfaces
- Clear and minimal contracts
- Clients depend only on what they need

### Common Anti-Patterns
- **Fat Interfaces**: Large interfaces with many unrelated methods
- **Marker Interfaces Abuse**: Meaningless tagging
- **One-Size-Fits-All APIs**

### Typical Violations
- Forcing implementations to add empty or unused methods
- Reusing interfaces for convenience rather than clarity

---

## D — Dependency Inversion Principle (DIP)

**High-level modules should depend on abstractions, not concrete implementations.**

### Good Practice
- Depend on interfaces or abstractions
- Low-level details plug into high-level policies
- Easy substitution and testing

### Common Anti-Patterns
- **Concrete Coupling**: Newing up dependencies directly
- **Framework Lock-In**: Business logic tied to infrastructure
- **Service Locator Abuse**: Hidden dependencies

### Typical Violations
- Hard-coded dependencies
- Static access to infrastructure components

---

## Summary Table

| Principle | Common Smell | Typical Consequence |
|---------|--------------|---------------------|
| SRP | God Object | Fragile, hard-to-change code |
| OCP | If-Else Explosion | Frequent regressions |
| LSP | Broken Substitution | Runtime errors |
| ISP | Fat Interfaces | Rigid, confusing APIs |
| DIP | Concrete Coupling | Untestable systems |

---

## Key Insight

> **SOLID violations trade short-term speed for long-term pain.**

The goal of SOLID is not abstraction for its own sake, but **designing systems where change is safe, local, and predictable**.


##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

## 
### 

The question 'Who am I?' is not really meant to get an answer. <BR/>
The question, 'Who am I?' is meant to dissolve the questioner. <BR/>
_Ramana Maharshi_

##

[Let It Go - (from "Frozen" soundtrack)](https://www.youtube.com/watch?v=YVVTZgwYwVo) <br/>
 <br/>
The snow glows white on the mountain tonight <br/>
Not a footprint to be seen <br/>
A kingdom of isolation <br/>
And it looks like I'm the queen <br/>
 <br/>
The wind is howling like this swirling storm inside <br/>
Couldn't keep it in, heaven knows I tried! <br/>
 <br/>
Don't let them in, don't let them see <br/>
Be the good girl you always have to be <br/>
Conceal, don't feel, don't let them know <br/>
Well, now they know! <br/>
 <br/>
Let it go, let it go  <br/>
Can't hold it back anymore <br/>
Let it go, let it go <br/>
Turn away and slam the door! <br/>
 <br/>
I don't care <br/>
What they're going to say <br/>
Let the storm rage on <br/>
The cold never bothered me anyway! <br/>
 <br/>
It's funny how some distance <br/>
Makes everything seem small <br/>
And the fears that once controlled me <br/>
Can't get to me at all! <br/>
 <br/>
It's time to see what I can do <br/>
To test the limits and break through <br/>
No right, no wrong, no rules for me I'm free! <br/>
 <br/>
Let it go, let it go <br/>
I am one with the wind and sky <br/>
Let it go, let it go <br/>
You'll never see me cry! <br/>
 <br/>
Here I stand <br/>
And here I'll stay <br/>
Let the storm rage on! <br/>
 <br/>
My power flurries through the air into the ground <br/>
My soul is spiraling in frozen fractals all around <br/>
And one thought crystallizes like an icy blast <br/>
I'm never going back <br/>
The past is in the past! <br/>
 <br/>
Let it go, let it go <br/>
And I'll rise like the break of dawn <br/>
Let it go, let it go <br/>
That perfect girl is gone! <br/>
 <br/>
Here I stand <br/>
In the light of day <br/>
Let the storm rage on <br/>
The cold never bothered me anyway! <br/>

##