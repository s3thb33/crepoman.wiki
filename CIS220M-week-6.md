`Seth Brunelle`
`Professor Edward Cauthorn`
`Object-Oriented Programming`
`11 October 2020`

***

# **Encapsulation and Information Hiding and Message Passing**

### Journal:

This week was important, but a bit overwhelming. I feel like I was forced into a lot of information that seemed redundant or unnecessary relating to the Enigma project. Some of the principles seemed contradictory but the biggest hurdle this week has been simply writing code. The systems of Java, C#, Python and the compilation-vs-interpretation, programming-vs-scripting uses compared to something like Ruby, JavaScript, or GlovePIE, coming this week at the problem mainly using Java, was frustrating. It seemed to be little things or tweaks in syntax that made the difference at compile time.

I spent quite some time mapping out an informal UML diagram for the completed system. This included the intricacies of method calls between objects within the encryption device class. The real-world model of objects worked well for visualizing the software counterparts. In fact, I built a model of an Enigma machine with a Pringles can and a PDF I found online for the rotors during this planning process.

Now, apart from the inner workings, there remains the focus of this week’s code assignment: initial interface. I prototyped a GUI using an editor online to give access to settings, current alignment, and “new message”. Since this Enigma cipher is a one-to-one mapping and, given identical settings, A->B and B->A, there is no need to distinguish between encrypting and decrypting. Furthermore, the important distinction between the real Enigma machine and our software program is that the current impetus seems to be for complete message translation in minimal steps from the user. No more, unless the option be given, will the user need to type and record letter-by-letter.

As I am new to Java, how to actually run a bit of code in the command line or load in Terminal and combine it with other small *.java’s that have their own functions is where I’m really hitting my learning curve here and will likely be seeking help.

All of the above said, I do expect I will be referring to these readings and information as I start to have a better appreciation for and greater need for the principles outlined here: in the hands-on portion of this class, and beyond to more programming as well. All this information and where it resides seems a Pandora’s box… best metaphor I could think of.
 
### Questions:

**1)	Why would I care if something is public, or private?**
>	If you care about privacy or about interoperability, class access modifiers allow these things. In addition, privacy and interoperability/modularity allows for fragmentation of large projects into smaller ones that can be coded independent of but also simultaneous with the rest said project. Only the necessary shared data can be made accessible by these access modifiers, which also makes debugging of the overall system much easier.

**2)	Can a class be private?**
>	Only an inner class can be private. 

**3)	What are the disadvantages of a private class?**
>	Private classes are only fully accessible by methods of their superclass.

**4)	If you have data in a program why would you want to hide it?**
>	If I can hide data, it can acquire value, and I can sell it.

**5)	What is the goal of information hiding?**
>	The goal of information hiding is efficient interoperability of objects.

**6)	Do you really need to know how something works?(make a stand and justify it)**
>	No. I don’t know how Microsoft Word works or how my computer works but I’m using them both in harmony to complete my goal of answering these questions.

**7)	What does Information Hiding have to do with Encapsulation?**
>	Information Hiding and Encapsulation are related because when information hiding is done well, only necessary or helpful information is known to a program, making it easier to group and organize. This grouping of software into units for organization and ease-of-use is called encapsulation.

**8)	One of the things that I find is that users of a language find Encapsulation a tool that adds to their productivity; why is that?**
>	When you use Encapsulation, similar or identical processes, methods, or objects can be called upon by reference more than once in a program without the need to write the same code twice. This not only can make code easier to read and edit, but it also can aid in debugging.

**9)	In the Stackify reading it provides and example of a CoffeeMachine; explain how that is a decent example of Encapsulation and Information Hiding?**
>	If it would actually compile or run, maybe I’d say, ‘yeah looks alright,’ but no.

**10)	What does this.beans mean?**
>	Variable ‘beans’ in object ‘this’.

**11)	What are Access Modifiers and what do they have to do with information hiding?**
>	Access modifiers in Java are ‘public,’ ‘private,’ ‘protected,’ and default. They define access levels for classes, variables, methods, and constructors. Basically who can see what.

**12)	What if an object has no Access Modifier, any thoughts of how they are considered in a program?**
>	If an object has no access modifier, it will default to be visible only to the package. I’d guess they’d be referred to as local objects.

**13)	What is another word for a message in OOP?**
>	Method Calling.

**14)	What do you gain when objects can communicate with each other?**
>	Abstraction. Scalability. Modularity.

**15)	Why do you suppose "being growable" is so important in OOP?**
>	We can not always know how our one piece of software may be useful as a part of a greater whole. Updates and patches often aren’t complete rewrites of a project. So anticipating small changes and being able to adapt to relevant needs is an important aspect in good OOP implementation.

**16)	What is the OCP and why do you care?**
>	The OCP is the open-closed principle: “Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification.” I care because I suspect I’ll need to better understand this concept for the Enigma project.

**17)	Why is OCP difficult?**
>	Because it hasn’t been made easier? I don’t see what could make it difficult, as it seems to be an exploration into how to make things easier. But then again, if it was too easy, it wouldn’t be difficult to open something that ought to be closed.

**18)	What do they mean by "Organize by Method"?**
>	Perhaps they are referring to the methods by which objects interact with one and other. This is a good way to group objects because it so often will group objects by their roles. If they communicate (message pass) in the same way, then their external behavior is similar and thus our communication is better organized.

**19)	Explain Parameter, Please.**
>	A parameter is a variable that is required as input for a function. Typically these would be environmental variables that do not change because of the function, they simply inform the function.

**20)	What is meant by "Abstraction"?**
>	Abstraction is grouping by similarity.

**21)	What are the essentials in an Abstraction?**
>	An abstraction should give you just enough information as is necessary to function but also enough restriction so that the role is exactly defined.

**22)	What is the difference between a method call and message passing?**
>	Emphasis. Technically, there is no difference, but when referencing message passing we imply a stronger focus on the message in hope of creating a better abstraction without the need to really worry about the objects being acted upon.

**23)	And passing a message does what in Computer Science?**
>	Message passing is a more abstract, unified technique for invoking processes or behavior compared to conventional programming where these functions may be directly invoked by name.

**24)	In your own words explain the Strategy Pattern.**
>	Say you have multiple strategies for solving a problem, or multiple algorithms for achieving a result. At runtime, before any of the algorithms compute, a strategy is chosen, or selected by context. This context can be set at the beginning of this pattern by an interface or a message pass.

**25)	What does message passing have to do with creating reusability?**
>	New implementations can be added to a program or objects/classes to a project because of the open-closed and SOLID principles by simply taking advantage of the message passing techniques existent in a system. This creates reusability and extensibility without having to make real changes to the original code, especially when that code may not be accessible, and only the information from message passing is.

**26)	I have long used messages as switches, how do you suppose that works?**
>	A message will inform an object of a state, and if the receiving object has a method that receives that state and sets a parameter or variable contained in the object, it will be acting as a switch.