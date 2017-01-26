As your client application, the company, and your team grows code complexity increases exponentially. Refactoring tools can help resolve some of the problems, but only for so long until the software patterns used at the beginning of development begin to reveal their limits.

Tiny changes in the API, like adding a field for a user profile picture, suddenly have trickle-down effects throughout the entire codebase. Before you know it, you are rewriting your entire application or spending hours on what used to be small bugs.

"Little updates" to the view like swapping a list for a grid now require restructuring your entire view. And if the old view components were making database calls and managing the logic of validating the data, this might affect thousands of lines of code. Before you know it, your developers are complaining that the application code "sticks", is "unmanageable", and needs to be completely rewritten. Managers stand back in shock wondering why in the world the same developer who was raving about how awesome the codebase was 2 months ago is now saying it is complete garbage.

The main reasons the codebase ends up like this is because at some point one of these will occur:

1. Your *M*odel changes (e.g. the API is expanded)
2. Your *V*iew changes (e.g. the UX or comps change)
3. Your *C*ontrol changes (e.g. refactoring of logic is required or business direction of company changes)

Each time this happens, the codebase becomes more complicated and more tightly intertwined like a box of christmas lights that gets a new strand added every development iteration.

Over time the MVC pattern was born to indicate separating the concerns of the Model, View, and Control of your application.

*Note: Sometimes the API is treated as a separate fourth component but it is normally categorized as part of the Control.*

# MVC Communication

How should the Model, View, and Controller communicate with each other? What are their responsibilities?

## Basic Approach

In its simplest scenario we could do this:

    class Model {...}
    class Controller {...}
    class View {...}
    
    window.model = new Model();
    window.controller = new Controller();
    window.view = new View();

As a team lead, we then just tell everyone that no control code goes in the view or model, etc.

Unfortunately before long developers are going to have differences of opinions on what is view logic and what is business logic. Is validating a form business logic or should that exist in the view? They will debate whether a property like `showPopup` should exist on the model or the view. And they will start to code references to the view into the Controller because it is faster or the particular situation seemed to call for it (e.g. opening a modal after a database call).

Despite our best efforts the codebase quickly becomes tightly coupled again and doing something that we thought should have been simple (like restyling popups) requires touching everything in the codebase.

## Assigning Basic Responsibilities

Let's break our problem into pieces.

The purpose of a client application is to satisfy humans. Therefore, all client application problems fall into one of two categories:

1. Application gives information to the human
2. Human gives instructions to the application 

The purpose of a client developer is to do the two things above without shooting their future selves in the foot by writing code that does not scale well. To do so, we not only divide our application into sections but we designate responsibilities to each part:

### View(s)

*On human interaction*: when it might affect the model, tell the controller what happened

### Model(s)

Just exist and take life's changes, like the dude.

### Controller(s)

*On view instruction*: make necessary API calls, perform business logic, and update the model.

### Unassigned Responsibilities

*Startup*: populate the model (defaults or from API)
*Startup*: give the view access to the controller/model
*Refresh View*: on a model change, refresh the minimum portion of the view necessary

These are the basic responsibilities *most* MVC frameworks start with. Details vary between frameworks and languages, particularly on the unassigned responsibilities. The details have lead to a large number of iterations on the MVC pattern which in many cases are called something different. For example the MVP (Model-View-Presenter) pattern. For the sake of simplicity, some have started to refer to any type of MVC pattern as an MV* pattern, since the area of control is often the most hotly debated.

## Startup: Populate Model

TODO

## Startup: Injection into the View

TODO

## Refreshing the View

*Model tells the view when it changes.* In this approach the view tells the model what properties are important for its proper display. The model dispatches an event to the view whenever one of those properties changes.
*Controller tells the view when to refresh.* This one is fairly straightforward, but has the limitation that when we want to only refresh a part of the view the controller needs to know which part. And if the controller has to know about something on the view, then we have not really separated the view and the control.

Given that we only have 3 components in our MVC, these are - naturally - the only mathematically possible options.

There are some options that seem . For example, when the view tells the controller to do something it provides a callback when the controller is done so that it knows when to refresh itself. The downside to this is that only the portion of the application that told the controller to do something gets an update when the model changes. Sometimes changing something (like a users name) means that lots of sections of the view need to be refreshed.