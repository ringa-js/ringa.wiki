# MVC: Separation of Concerns

As your client application, the company, and your team grows, the complexity increases of your codebase increases exponentially. Refactoring tools can help resolve some of the problems that come up, but this only helps for so long as the software patterns applied at the beginning of development begin to reveal their limits.

Tiny changes in the API, like adding a field for a user profile picture, suddenly have trickle-down effects throughout the entire codebase.

Little updates to the graphical comps like swapping a list for a grid now require restructing a ton of view components. And if the old view components were making database calls and managing the logic of validating the data, suddenly a tiny change like swapping one view component might affect thousands of lines of code.

At some point one of these will occur:

1. Your *M*odel changes: the API will be updated
2. Your *V*iew changes: the UX or comps will change
3. Your *C*ontrol changes: refactoring of logic will be required or business direction of company will change

As a result, the generic term MVC was born indicating a separation in concerns between the Model, View, and Control of your applications.

Like at the beginning of Part 1, we are now faced with the big....

# Problem 2: Program MVC Communication

Just how should the Model, the View, and the Controller communicate with each other?

## Approach 1: Basic

In its simplest scenario we could do this:

    class Model {...}
    class Controller {...}
    class View {...}
    
    window.model = new Model();
    window.controller = new Controller();
    window.view = new View();

As a team lead, we then just tell everyone that no control code goes in the view or model, etc.

Unfortunately before long developers are going to have differences of opinions on what is view logic and what is business logic. Is validating a form business logic or should that exist in the view? They will debate whether a property like `showPopup` should exist on the model or the view. And they will start to code references to the view into the Controller because it is faster or the particular situation seemed to call for it (e.g. opening a modal after a database call).

In a short period of time, despite our best efforts the codebase is tightly coupled again and doing something that we thougth should have been simple (like restyling all our application popups) requires touching everything in the codebase. Again.

## Approach 2: Wholeistic

Let's take a step back and break our problem into simple pieces.

The purpose of a client application is to satisfy humans. Therefore, all client application problems fall into one of two categories:

1. Application gives information to the human
2. Human gives instructions to the application 

The purpose of a client developer is to do the two things above without shooting their future selves in the foot by writing code that does not scale well. To do so, we not only divide our application into sections but we designate roles to each part:

### View

1. *On human interaction*: when it might affect the model, tell the controller what happened
2. *On model change*: refresh only the portion of the view that needs refreshing

### Model

Just exist and take life's changes, like the dude.

### Controller

1. *On application startup*: make appropriate calls to populate the model
2. *On view instruction*: make necessary API calls, perform business logic, and update the model.

These are the boiled-down generic responsibilities *most* MVC frameworks assign. Details vary across frameworks and languages. Sometimes the controller updates the view when the model changes, for example. The point is that responsibilities are clearly designated before coding begins or you will have a fiasco of a refactor or rewrite on your hands in the near future if your application is a success.

As mentioned, one hotly debated area is how to tell the view when to update itself. Due to the sheer size and complexity of most DOM trees, it is ridiculously expensive to refresh the entire page for every model change (like in the old days of POST requests). As a result, there are three primary ways to solve this:

*Model tells the view when it changes.* In this approach the view tells the model what properties are important for its proper display. The model dispatches an event to the view whenever one of those properties changes.
*Controller tells the view when to refresh.* This one is fairly straightforward, but has the limitation that when we want to only refresh a part of the view the controller needs to know which part. And if the controller has to know about something on the view, then we have not really separated the view and the control.

Given that we only have 3 components in our MVC, these are - naturally - the only mathematically possible options.

There are some options that seem . For example, when the view tells the controller to do something it provides a callback when the controller is done so that it knows when to refresh itself. The downside to this is that only the portion of the application that told the controller to do something gets an update when the model changes. Sometimes changing something (like a users name) means that lots of sections of the view need to be refreshed.