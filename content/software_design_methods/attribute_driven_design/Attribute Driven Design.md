Architecture design is performed in a series of rounds across the development of
a software project. Each design round may take place within a project increment
such as a sprint. Within these rounds, a series of design iterations is performed.
Perhaps the most important characteristic of the ADD method is that it provides
detailed, step-by-step guidance on the tasks that have to be performed inside the design iterations (see Chapter 7 for a comparison with other design methods).
When ADD appeared, it was the first method to focus specifically on quality
attributes and their achievement through the selection of different types of
structures and their representation through views. Another important
contribution of ADD was that it recognized that analysis and documentation are
an integral part of the design process. Although ADD was and is a major
contribution in the field of software architecture, we believe that its adoption
within the practitioner community has been limited by a number of inherent
weaknesses, as discussed in Section 1.4.
ADD has been used successfully for more than 15 years. The world of
software has changed dramatically since ADD’s introduction, however, and even
more since version 2.0 was published in 2006. For this reason, and to address the
weaknesses of version 2.0, we have decided to create ADD 3.0. Henceforth, we
will simply refer to this method as ADD. Figure 3.1 shows the steps and artifacts
associated with ADD and in the following subsections we provide an overview
of the activities in each of its steps.

Attribute Driven Design is described in the Book "[Designing Software Architectures: A Practical Approach](https://www.oreilly.com/library/view/designing-software-architectures/9780134390857/)" by Humberto Cervantes and Rick Kazman.


![[add_steps.png]]

## Step 1: Review Inputs
Before starting a design round, you need make sure that the inputs to the design
process are available and correct. First, you need to ensure that you are clear
about the purpose for the design activities that will ensue. The purpose may be,
for example, to produce a design for early estimation, to refine an existing
design to build a new increment of the system, or to design and generate a
prototype to mitigate certain technical risks (see Section 2.4.1 for a discussion of
the design purpose). Also, you need to make sure that the other drivers needed
for the design activity are available. These include primary functional
requirements, quality attribute scenarios, architectural constraints, and concerns.
Finally, if this is not the first design round, or if this is not greenfield
development, an additional input that you need to consider is the existing
architecture design.
At this point, we assume that primary functionality and quality attribute
scenarios have been prioritized, ideally by your most important project
stakeholders. (If not, there are techniques that you can employ to elicit and
prioritize them, as discussed in Sections 2.4.2 and 2.4.3.) You, as the architect,
must now “own” these drivers. You need to check, for example, whether any
important stakeholders were overlooked in the original requirements elicitation
process, or whether any business conditions have changed since the
prioritization was performed. These drivers really do “drive” design, so getting
them right and getting their priority right is crucial. We cannot stress this point
strongly enough. Software architecture design, like most activities in software
engineering, is a “garbage in, garbage out” process. The results of ADD cannot
be good if the inputs are poorly formed.
As a rule of thumb, you should be able to start designing if, besides the design
purpose, constraints, and initial architectural concerns, you have established the
primary use cases and the most important quality attribute scenarios. This, of
course, does not mean you will make decisions only about these drivers: You
still need to address other quality attribute scenarios, use cases and architectural
concerns, but these can be treated later on.
The drivers become part of an architectural design backlog that you should
use to perform the different design iterations. We discuss this idea in more depth
in Section 3.8.1.
## Step 2: Establish the Iteration Goal by Selecting Drivers
A design round represents the architecture design activities performed within a
development cycle if an iterative development model is used, or the whole set of
architecture design activities if a waterfall model is used. Through one or more
rounds, you produce an architecture that suits the established design purpose.
A design round is generally performed in a series of design iterations, where
each iteration focuses on achieving a particular goal. Such a goal typically
involves designing to satisfy a subset of the drivers. For example, an iteration
goal could be to create structures from elements that will support a particular
performance scenario, or that will enable a use case to be achieved. For this
reason, when performing design, you need to establish a goal before you start a
particular design iteration. As we will discuss in Section 3.3, depending on the type of system whose architecture is being designed, there may be a “best”—or at least strongly
suggested—ordering of the iteration goals that need to be addressed. For
example, for a greenfield system in a mature domain, your initial goal is
typically to identify an overall structure for the system by choosing a reference
architecture.
## Step 3: Choose One or More Elements of the System to Refine
Satisfying drivers requires you to produce one or more architectural structures.
These structures are composed of interrelated elements, and those elements are
generally obtained by refining other elements that you previously identified in an
earlier iteration. Refinement can mean decomposition into finer-grained
elements (top-down approach), combination of elements into coarser-grained
elements (bottom-up approach), or improvement of previously identified
elements. For greenfield development, you can start by establishing the system
context and then selecting the only available element—that is, the system itself
—for refinement by decomposition. For existing systems or for later design
iterations in greenfield systems, you normally choose to refine elements that
were identified in prior iterations.
The elements that you will select are the ones that are involved in the
satisfaction of specific drivers. For this reason, when design is performed for an
existing system, you need to have a good understanding of the elements that are
part of the as-built architecture of the system. This may involve some “detective
work”, reverse engineering, or discussions with developers.
We have presented steps 2 and 3 in the order they appear in the method. That
is to say, step 2 precedes step 3. However, in some cases you may need to
reverse this order. For example, when designing a greenfield system or when
fleshing out certain types of reference architectures (as we will show in Chapter
5), you will, at least in the early stages of design, focus on elements of the
system and start the iteration by selecting a particular element and then consider
the drivers that you want to address.
## Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers
Choosing the design concepts is probably the most difficult decision you will
face in the design process, because it requires you to identify alternatives among design concepts that can be used to achieve your iteration goal, and to make a
selection from these alternatives. As we saw in Section 2.5, different types of
design concepts exist, and, for each type, there may be many options. This can
result in a considerable number of alternatives that need to be analyzed to make
a choice. In Section 3.4, we discuss the identification and selection of design
concepts in more detail.

## Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces
Once you have selected one or more design concepts, you must make another
design decision, which involves instantiating elements out of the design
concepts that you selected. For example, if you selected the Layers pattern as a
design concept, you must decide how many layers will be used, since the pattern
itself does not prescribe a specific number. In this example, the layers are the
elements that are instantiated. In certain cases, instantiation can mean
configuration. For example, you may have dedicated an iteration to selecting
technologies and associating them with the elements in your design. In further
iterations, you might refine these elements by making finer-grained decisions
about how they should be configured to support a particular driver, such as a
quality attribute.
After instantiating the elements, you need to allocate responsibilities to each
of them. For example, in a typical web-based enterprise system, at least three
layers are usually present: the presentation layer, the business layer, and the data
layer. The responsibilities of these layers differ: The responsibilities of the
presentation layer include managing all of the user interactions, whereas the
responsibilities of the data layer include managing the persistence of data.
Instantiating elements is just one of the tasks you need to perform to create
structures that satisfy a driver or a concern. The elements that have been
instantiated also need to be connected, to allow them to collaborate with one
another. This requires the existence of relationships between the elements and
the exchange of information through some kind of interface. The interface is a
contractual specification of how information should flow between the elements.
Section 3.5 provides more details on how the different types of design concepts
are instantiated and how structures are created, and Section 3.6 discusses how
interfaces can be defined.
## Step 6: Sketch Views and Record Design Decisions
At this point, you have finished performing the design activities for the iteration. Nevertheless, you may not have taken any actions to ensure that the views—the
representations of the structures you created—are preserved. For instance, if you
performed the previous step in a conference room, you probably ended up with a
series of diagrams on a whiteboard. This information is essential, and you need
to capture it so that you can later analyze and communicate it to other
stakeholders.
The views that you have created are almost certainly incomplete, so these
diagrams may need to be revisited and refined in a subsequent iteration. This is
typically done to accommodate elements resulting from other design decisions
that you will make to support additional drivers. This factor explains why we
speak of “sketching” the views in ADD—that is, creating a preliminary type of
documentation. The more formal, more fully fleshed-out documentation of these
views—should you choose to produce them—occurs only after a number of
design iterations have been finished (as part of the architectural documentation
activity discussed in Section 1.2.2).
In addition to storing the sketches of the views, you should record the
significant decisions that are made in the design iteration, and the reasons that
led to these decisions (i.e., the rationale), to facilitate later analysis and
understanding of the decisions. For example, decisions about important tradeoffs
might be recorded at this time. During a design iteration, decisions are primarily
made in steps 4 and 5. Section 3.7 provides further information on how to create
preliminary documentation during design, including creating sketches, recording
design decisions and their rationale.
## Step 7: Perform Analysis of Current Design and Review Iteration Goal and Achievement of Design Purpose
By the time you reach step 7, you should have created a partial design that
addresses the goal established for the iteration. Making sure that this is actually
the case is a good idea, so as to avoid unhappy stakeholders and later rework.
You can perform the analysis yourself by reviewing the sketches of the views
and design decisions that you recorded, but an even better idea is to have
someone else help you review this design. We do this for the same reason that
organizations frequently have a separate testing/quality assurance group:
Another person will not share your assumptions, and will have a different
experience base and a different perspective. Pulling in someone with a different
point of view can help you find “bugs”, in both code and architecture. We
discuss analysis in more depth in Chapter 8. Once the design performed in the iteration has been analyzed, you should
review the state of your architecture in terms of the established design purpose.
This means considering if, at this point, you have performed enough design
iterations to satisfy the drivers that are associated with the design round as well
as considering whether the design purpose has been achieved or if additional
design rounds are needed in future project increments. Section 3.8 describes
simple techniques that allow you to keep track of design progress.
## Iterate If Necessary
Ideally, you should perform additional iterations and repeat steps 2 to 7 for every
driver that was considered as part of the input. More often than not, such
iterations are not possible because of time or resource constraints that force you
to stop the design activities and move on to the next activities in the
development process—typically implementation.
What are the criteria for evaluating if more design iterations are necessary?
We let risk be our guide. You should at least have addressed the drivers with the
highest priorities. Ideally, you should have assured that critical drivers are
satisfied or, at least, that the design is “good enough” to satisfy them. Finally,
when performing iterative development, you can choose to perform one design
round in every project iteration. The first rounds should focus on addressing the
drivers, while subsequent rounds focus on making design decisions for other
requirements that were not selected as drivers but that need to be addressed
nonetheless.