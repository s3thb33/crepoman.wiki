`Seth Brunelle`
`Professor Edward Cauthorn`
`Object-Oriented Programming`
`4 October 2020`

***

## **Access: Methods and Control**

**1)	What is a class?**
> 	A class is an abstraction of an object that could contain objects that fit the definition set by the class. A class is a set of like objects.

**2)	How many classes can you have in a program?**
> 	There is no limit to the number of classes you can write into a program. But consider this: If you were making an imaginary alphabet, how many letters would it have? At some point of complexity you’d likely stop adding letters and start focusing on the balance between functionality and efficiency.

**3)	Classes are an "object," or so they say, but what is an object?**
> 	An object is, effectively, a value for referencing. Classes can be referenced by name in the rest of the program. Because they are self-contained they can be viewed as “objects” in the system. They can be called upon to return information via functions and/or methods, like an “actual” object. But the distinction in our lexicon as programmers lies in the context, because an object is an instance of a class. But then again, an object is an abstract data type often defined as a class, the same class that defines the properties of its instance objects. Basically, if it can be drawn as its own bubble in a UML diagram, it’s probably safe to call it an object.

**4)	What is the one thing that an object should do?**
> 	An object should store data.

**5)	Who builds objects?**
> 	God builds.

**6)	What do the sun and a soccer ball have in common?**
> 	Matter under pressure maintain their respective shapes.

**7)	Why would you want to Encapsulate data?**
> 	Encapsulating data provides a means of security and efficiency to a program, while allowing a uniform complexity of how data is accessed from different objects. This also allows functions to use data from objects by means of accessor methods without changing the encapsulated data.

**8)	In our Enigma Machine, we want a letter set, a collection of valid input values into a machine. Let's say it is the following: 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789abcdefghijklmnopqrstuvwxyz! ".?', is there a way I can hide this and use it, so no one else ever touches it?**
> 	Yes. There are likely many ways in different languages and syntaxes and strategies of how to do this, but in OOP with encapsulation, this could be the gist: Encapsulate the valid input values in an object in a class and restrict access by making the accessor method private. Use a “key” object of the same type to use a method to access the “set” object variables. In addition, one could define within your method how the data gets from object to user for further security.

**9)	How many access methods in Java?**
> 	There are five specifiers for controlling access to methods in Java.

**10)	If a method has an access method of private, can you still call it and use it?**
> 	An object of the same class in which the method was defined can use the method.

**11)	The stack overflow on controlling access in Python is short, is it too short, or did you find it clear?**
> 	I’ve found that I’m always needing a cheat sheet to recognize and understand syntax. Beyond that, the code itself seems wasteful in length and lacking in a real goal for a function. I was lost. I found the code to be too long and any kind of reasoning to be lacking in exposition to someone who doesn’t already seem to understand the goal. He describes what he’s trying to do but doesn’t mention why. That’s where I get hung up.

**12)	What is an ADT?**
> 	An Abstract Data Type is defined by its behavior from the point of view of the user. It is a mathematical model describing potential values of and possible operations on the data.

**13)	Why do we use ADT?**
> 	We use ADT for the design and analysis of algorithms, systems, and structures. They are universal in that they are not directly represented as ADT’s in most programming languages. 

**14)	What would you think would be a fundamental ADT for this project?**
> 	Rotor setting/value displayed by rotor is a fundamental ADT that underlies the mappings from rotor to rotor in addition to being a determining factor in the rotor position of other rotors.

**15)	What is the difference between a class and an ADT?**
> 	A class lays the blueprint for objects and methods. An ADT is a set that lays the rules for behavior and interaction of data allowed by the type. An ADT is an abstracted data type that can be used anywhere the system will allow. The class is self-contained and is its own.  

**16)	Can you have an Instance of an ADT?**
> 	An instance of an ADT like the integers might be an integer like 3.

**17)	Can you have a Private ADT?**
> 	No, ADT’s are not methods or classes but are a more abstract concept that can be used in the formation of them.

**18)	Can you have a Private Class?**
> 	Yes, you can have a private class.

**19)	What does an ADT bring to your project?**
> 	Design structure and focus. A mathematical approach to method and structure design is easier when working with an ADT because of how the data is defined: as a part; by its behavior.

**20)	How does an ADT Localize things?**
> 	ADT’s localize data by their behavior. When the behavior or structure of the ADT changes, but the role in the system does not, and the ADT is referenced as such by the code, there is no need to change the code.

**21)	Are ADT intuitive?**
> 	ADT are intuitive and powerful. Coming from a math background, the more abstract the better, for me.

**22)	Should they be intuitive?**
> 	Yes. We use mathematical objects defined similarly in our daily lives. ADT’s have scope. This allows them purpose and flexibility, two important components of any system actor.

**23)	The last reading of Geeks for Geeks is one of the best examples of interactivity; what do you think?**
> 	I like the interactivity and freedom to experiment. I wish this was the first reading. Then moving forward with questions to reference I wouldn’t have been asking myself, “Why?” so much. I understand how we’re still at the syntax stage, but I think including a little more math or creative problem solving into the mix might spice things up. I feel a “Hello World” vibe with these methods that solely exist to print strings.
> 	The methods for storing and accessing private data is still a bit confusing for me. I think more interaction with pages like the Geeks for Geeks, but about Data Encapsulation, could clear things up a bit for me.
