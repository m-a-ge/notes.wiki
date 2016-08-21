TO DO:
 * http://www.tutorialspoint.com/object_oriented_analysis_design/ooad_object_oriented_paradigm.htm

Interconnected topics:
* Object-Oriented Analysis: what is the problem
* Object-Oriented Design: how we are going to solve it
* Object-Oriented Programming: implementation of designed solution in one of programming languages

# Objects
An object has:
* identity (name)
* attributes (data)
* behavior

# Classes
Class is a blueprint of an object

Object is a noun

Class describes attributes and behavior of an object. So, every Class has:
* name (type)
* attributes (properties, data)
* behavior (operations, methods)

Creating a object is an instantiation


# Abstraction
* focus on the essentials
* ignore the irrelevant
* ignore the unimportant

# Encapsulation
* data hiding
* "black boxing"
* reducing dependencies inside your application

# Inheritance
* code reuse

Superclass (parent class), subclass (child class)

Multiple and single inheritance

# Polymorphism
"Many forms"

* overriding methods of Superclass in subclasses

# Object-Oriented Analysis and Design
There are the following steps in designing the system:
1. Gather Requirements
2. Describe the app
  * use case
  * user story
3. Identify the main and most important objects
4. Describe the Interactions between the objects
5. Create a Class Diagram

## Gather Requirements | Requirement Analysis
* Functional Requirements: what does it do?<br/>
Features / Capabilies
* Non-functional Requirements: what else?<br/>
Documentation / Help / Legal / Performance / Support / Security

System __must__  ...

Application __must__ ...

### FURPS / FURPS+
* __Functional__ requirements
* __Usability__ requirements
* __Reliability__ requirements
* __Performance__ requirements
* __Supportability__ requirements
* + __Design__ requirement
* + __Implementation__ requirement
* + __Interface__ requirement
* + __Physical__ requirement

## Describing the system
### Use Case
* Title: __what__ is the goal? (Register new member, Transfer funds, Create new page)
* Actor: __who__ desires it? (User, Customer, Member, Administrator, ACMESystem)
* Scenario: __how__ is it accomplished? (A paragraph describing the scenario in detail)

Example:
> Title: Purchase items<br/>
> Actor: Customer
> 
> Scenario: Customer reviews items in shopping cart. Customer provides payment and shipping information. System validates payment information and responds with conformation of order and provides order number that Customer can use to check on order status. System will send Customer a conformation of order details and tracking number in an email.  

Prompt questions:
* Who performs a system administration?
* Who manages system and security?
* What happens if the system fails?
* Is anyone looking at performance metrics or logs?

Use Case Diagram

### User Story
As a ... (type of user)

I want ... (goal)

so that ... (reason or benefit)

### Use Cases vs User Stories
User Stories | Use Cases 
------------ | ---------
short - one index card | long - a document
one goal, no details | multiple goals and details
informal | casual to (very) formal
"placeholder for conversation" | "record of conversation"

# UML | Unified Modeling Language
UML is used to show internal structure of the system

## References

* [Foundations of Programming: Object-Oriented Design](https://www.lynda.com/Java-tutorials/Foundations-Programming-Object-Oriented-Design/96949-2.html)