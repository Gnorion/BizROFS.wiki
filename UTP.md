Some thoughts on how UTP relates to ROFS

## Entities
Entities may be defined in table format.
For example

<img width="591" height="174" alt="image" src="https://github.com/user-attachments/assets/e4defcda-8429-4799-8922-153fe94811f6" />

Here two entities are shown in a single table. Only those attributes that are intrinsic to that entity are defined here.

## Relationships
Relationships between entities can also be defined in table format

<img width="392" height="154" alt="image" src="https://github.com/user-attachments/assets/07d02061-9a5e-4273-8d09-9196ec3dda83" />

## Representing as a Diagram
From the information in these two tables we can draw diagrams (graphs) to show various aspects of the model

For example here is a UML style diagram

<img width="456" height="449" alt="image" src="https://github.com/user-attachments/assets/9645a82a-14c1-4216-a893-da342c749d60" />

The boxes represent the entities (person, car, human). The lines represent the relevant relationships between the entities
* The name of the entity is in the first section
* Intrinsic properties are shown in the second section.
* Inherited properties are in the third section
* Virtual properties (arising from the relationship definitions) are in the fourth section

An entity will always have all of the intrinsic properties. 

The inherited and virtual properties will depend in what relationships are defined in the project where the entity is used.

Virtual properties may be thought of as functions that return instance(s) of the associated class. 

Such functions will automatically adjust when associated instances are added or deleted (so the programmer does not need to handle it). These functions will also adhere to any cardinality (or other) constraints defined in the relationships table. [note: the behavior is similar to the Aion Association class)

If an inverse relationship needs to be defined then it is a separate row in the relationships table


If we had to define a lot of different relationships between the same entities we might put them in a separate table like this:

<img width="862" height="312" alt="image" src="https://github.com/user-attachments/assets/7d97a2ad-48b9-4933-bc98-8a68b1b2b3f1" />

Any constraints on which instance of the classes can be associated can also be defined in the constraint column in two ways.

1. If the constraint is simple we can just write it in the relationships constraint column (using OCL or CL).

1. If its more complex we can defined a separate decision table and refer to it in the constraint like this:

<img width="499" height="137" alt="image" src="https://github.com/user-attachments/assets/39375134-f333-48dd-aa11-c4865c77dfaf" />

By using a decision table we can handle any complexity of constraint and we can add suitable messages to describe why the association is invalid.
And because its a decision table we can us VV to check it.


# JSON Equivalents
## Entities
<img width="333" height="378" alt="image" src="https://github.com/user-attachments/assets/5cb32c1c-3224-4f90-a950-240407af6f5a" />

## Relationships
<img width="631" height="264" alt="image" src="https://github.com/user-attachments/assets/07c85603-c774-4eab-9ba0-e0358e999856" />
