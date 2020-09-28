Youtube: https://youtu.be/PcjQYSf-b0U

We want to define how our cipher will interact with people so that a people can define how they interact with the cipher and know what they can expect from the interaction.

Use Case diagrams are used for application design. Use Case diagram components may include systems, actors, use cases, and relationships. The first thing you need to do when constructing a use case diagram is define your user(s). You can examine the possibilities or opportunities for customization of a project with and within a Use Case diagram. Yes.

On comparing story boards with case-use diagrams: depending on who's making the Use Case diagram or writing the story board, they may be the same thing. Actors in a Use Case diagram only have to be human when the use case requires them to be human. Application Diagrams can be similar to their Use Case counterparts, but they abstract different relationships.

An Abstract Use case refers to the sometimes myriad use cases possible defined by the system. It is one use case that encompasses all the capabilities of the system. It's definition can be reached by abstracting all subsequent use cases up, and its definition can be used to contain branching requirements of the abstract use case. Case behaviors are plotted by the flow from actors to systems, relationships between use cases, and back to actors.

When building a Use Case diagram, it doesn't matter much whether you build from the ground up with a General use-case, or work backwards from a specific use-case. You will simply run into different artifacts along the path of construction. I'm in the latter camp. "The first time, there's a rule. The second time, there's an exception. The third time, the exception becomes the rule." Exceptions prove (originally in the British sense of test/verify) the rule. So why not start with cases that may be exceptions to find out what rules work?

Emulation. Now this one I want to tackle more than I think is possible or necessary here, and I would talk about my experience in input emulation. What I learned by layering levels of input into a system because I wanted to create a new interface without the luxury of direct access to application objects was the WHY's of system design. I knew what I wanted to achieve by using the system, but until I tried to emulate the control aspect of the system, I didn't fully understand the intentions of the original design. Emulation allows you to ask, "why?”, in degrees, without compromising your final product. Allowing you to test, test, and test again.

We use Lucidchart so we're all using Lucidchart. I can't name Lucidchart competitors.

In a use case diagram you need enough detail so as to clearly communicate the intentions of your design. Ideally, a use case diagram should be built by more than one person because each person might have a different perspective on how they might use or interact with the system.

An association is an abstract connection between an actor and a use-case. The association may indeed be a one-way interaction, but for the purposes of the diagram, when the line drawn connecting the actor and use-case is solid and without arrows or further identifying information, it simply implies that the actor is involved in the use-case. In my enigma machine diagram I have one actor, the Primary Actor. A Secondary Actor can act in use cases prompted by the primary actor. Primary Actors prompt use of the system and Secondary Actors react. Our use-cases use verbs so we can distinguish actions from data.