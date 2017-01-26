As a general rule, whenever the controller is told to do something we should always assume it is asynchronous. The reason is that if an action changes from synchronous to asynchonous we do not want to have to update any of the other code in the controller or the application.

This is the underlying rule behind the development of Javascript Promises: provide a core pattern and library for developers to follow to add asynchronous code to their application.

Ringa was originally developed before promises and it provided a unique solution. That said, it does have built-in support for promises so that your team can get the best of both worlds.

# Decouple the View

Consider the following code:

    // In View Component when user types in a username
    usernameChangeHandler(event) {
      this.user = Controller.getUserByUsername(event.username);
      this.refresh();
    }

Our first problem is that this assumes that all of the users have been loaded into our view. Our second problem is that we are storing the model in the view. If the controller needs to make an API call, the data will not be available immediately after calling `getUserByUsername()`. As a result, we need to add a callback. Using promises it might look like this:

    // In View Component when user types in a username
    usernameChangeHandler(event) {
      let promise = Controller.getUserByUsername(event.username);
      
      promise.then(result => {
        this.user = result.data;
        this.refresh();
      });
    }

This is better! Now the controller can return immediately if the user has already been loaded and cached or it can return later once the API call has completed. The view is no longer concerned with that responsibility and the controller can be greatly changed without needing an update to the view.

But now we have another problem. What if other components in the application also need to be notified when this user object has been updated? It should not be the responsibility of this view component to tell the entirety of the rest of the application that the selected user has changed! By coupling our `user` model to the view, we have greatly limited ourselves. We need to let the controller update the model and notify the view that something has changed. Here is one way this can be done:

    // In View Component when user types in a username
    usernameChangeHandler(event) {
      Controller.getUserByUsername(event.username);
    }
    // Called when the model is changed for any reason
    userChangeHandler(user) {
      this.user = user;
      this.refresh();
    }
    
In this scenario, the view component just tells the controller about a human interaction (typing a username) and then simply waits for the model to change. All responsibility of control has been passed to the controller.