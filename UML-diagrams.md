# _**UML diagrams**_ : 
The Unified Modeling Language (UML) is a general-purpose, developmental, modeling language in the field of software engineering that is intended to provide a standard way to visualize the design of a system. They help in understanding the project in a better way.
They are classified into various types including Use Case diagrams, Sequence diagrams, Data Flow diagrams, Activity diagram, State Machine diagram.

## _**1. Use Case Diagrams :**_
Use case diagrams are usually referred to as behavior diagrams used to describe a set of actions (use cases) that some system or systems (subject) should or can perform in collaboration with one or more external users of the system (actors). Each use case should provide some observable and valuable result to the actors or other stakeholders of the system. 
In my instance of Domestic Airline Ticket Reservation,
Actors include : Web user(New User & Registered User), Admin.
* A **New User** needs to create an account before booking tickets.
* A **Registered User** can login with required credentials. He can enter the city names as his starting point and destination and search best flights as per his dates. He pays the amount online through debit/credit cards or through BHIM UPI. The payment is validated by the bank. He can cancel the ticket and expect refund from the bank.
* The **Admin** receives all the data entered by the user. He checks the availability of seats, updates ticket status for the user to check.

## _**2. Data Flow Diagrams :**_
Data Flow Diagram (DFD) provides a visual representation of the flow of information (i.e. data) within a system. By drawing a Data Flow Diagram, you can tell the information provided by and delivered to someone who takes part in system processes, the information needed to complete the processes and the information needed to be stored and accessed.
In this instance, 
* The process which is ticket reservation is placed in the center within a rectangular container. All the rectangles indicate the external entities involved(User, Bank, Admin). 
* The arrows point the flow of information with its direction. The arrow caries information above it which tells us the activity happening between the system and an external entity. 
* Eg. : User enters data and is received in the system that can be accessed by the admin. The bank receives payment from the registered user and bank refunds the user if necessary.

## _**3. Sequence Diagrams :**_
A sequence diagram simply depicts interaction between objects in a sequential order i.e. the order in which these interactions take place. We can also use the terms event diagrams or event scenarios to refer to a sequence diagram. Sequence diagrams describe how and in what order the objects in a system function. 
 Sequence Diagrams basically have lifelines which are named elements which depict an individual participant in a sequence diagram. So basically each instance in a sequence diagram is represented by a lifeline. Lifeline elements are located at the top in a sequence diagram.
In this instance,
* Lifelines are indicated as Registered User, Admin and Bank.
* The arrows indicate the flow of information and their respective direction.
* The arrows are given with numbers which indicate the sequence. The numbers range from 1 to 10 in our instance.

