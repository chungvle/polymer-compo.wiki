# Web Application Composition Using Polymer-compo
**Polymer-compo** is a set of custom elements designed to support declarative composition of applications from web components. In addition, **polymer-compo** supports history management using pushState/popState. **Polymer-compo** is implemented using Google Polymer 1.0.

This page describes key concepts behind **polymer-compo**, and its approach toward **application composition**.

**Google Polymer 1.0:** [Polymer](https://github.com/Polymer/polymer) lets you build encapsulated, reusable elements that work just like HTML elements, to use in building web applications. In addition, [Polymer](https://www.polymer-project.org/1.0/docs/devguide/feature-overview.html) elements are: 
* Responsive to property and attribute changes
* Responsive to methods that manipulate its internal state.

These are fundamental in supporting declarative composition which is the goal of polymer-compo. Without Google Polymer 1.0, this project would not be possible.

**Declarative Composition**: A web application consists of one or more views. **Polymer-compo**’s application composition approach involves composing such views to build up the applications. Composition can be done declaratively which doesn’t involve writing JavaScript code. More importantly, key events and transitions are defined explicitly making the resulting apps easier to understand and robust.

**View Composition:** A view is any UI component that has a presence in a browser window. For example, an input element can be a view; a list of items is another view. Using polymer-compo, a view is composed into an app in the following way:
* a container for the composed view is defined in the application shell. In our example, the app simply defines an app logo, and a container for an input view called inputContainer. 
* a container is usually an HTML `<div></div>` element.
* the resulting app has the Input View bound to the container.

<img src="https://github.com/chungvle/polymer-compo/wiki/images/ViewComposition.PNG" width="500" alt="View Composition Illustration">
   
**Declarative Composition using State/Event/Transition**: Composition is defined using States, Events, and Transitions.
* a view is rendered by a component which is any Polymer custom element with an interface
* a component is encapsulated by a State providing an interface to its: 
    * input params, 
    * output params, and 
    * views.

<img src="https://github.com/chungvle/polymer-compo/wiki/images/InputState.PNG" width="300" alt="Input State Illustration">
   

* a State is composed into an app via an Event which is triggered by actions including user interactions with the user interface
* when the Event happens, a Transition sends the event values to the State, and connects the View supported by the State to the container defined in the app.
   

<img src="https://github.com/chungvle/polymer-compo/wiki/images/ApplicationStartEvent.PNG" width="250" alt="Application Start Event Illustration">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/ApplicationStartEventDefinition.PNG"  width="400" alt="Application Start Event Definition Illustration">
   
**Managing Multiple Views using State Manager**: In general, an application contains multiple views which are supported by a multitude of States, Events and Transitions. A State Manager defines all the Components, States, Events and Transitions needed for an application. A State Manager is defined within the context of a Composition, which defines an interface to start the application, and to handle history management. The simplest composition includes a state manager as described here. In other cases, a composition might contain other compositions. 
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/StateManager.PNG" width="200" alt="State Manager Illustration">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/StateManagerDefinition.PNG"  width="400" alt="State Manager Definition Illustration">
   
**A Composed Application with Multiple Views**: Let’s expand our example to include multiple views.
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/MultipleViews.PNG"  width="500" alt="Multiple Views Illustration">
   
The application shell now defines three containers: Input Container, List Container and Detail Container. The composed application is filled with the corresponding views. In practice, this is a common application pattern. 
* The Input View prompt the user to enter a keyword. For example, an application providing information for City might prompt the user to enter a city name.
* The List View sends the input as a search term to some kind of web services to receive a list of results. Flickr and YouTube are good examples of this type of web services. The result is a list of meta data for pictures or video, respectively. When the user clicks on an item in the list, 
* the Detail View is rendered using the information provided in the item. In the case of Flickr, the Detail View renders a picture while Youtube would render a video player.

The ListState is introduced to add the ListView to the app. This is triggered by an input entered by the user into the Input View:
    
<img src="https://github.com/chungvle/polymer-compo/wiki/images/InputSelectedEventTransition.PNG"  width="250" alt="Input Selected Event Transition Illustration">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/InputSelectedEventTransitionDefinition.PNG"  width="400" alt="Input Selected Event Transition Definition Illustration">
    
Finally, the DetailState is introduced to add the DetailView to the app. This is triggered by the user selecting an item in the list.
    
<img src="https://github.com/chungvle/polymer-compo/wiki/images/ItemSelectedEventTransition.PNG" width="250" alt="Item Selected Event Transition Illustration">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/ItemSelectedEventTransitionDefinition.PNG" width="400" alt="Item Selected Event Transition Definition Illustration">
    
As described above, compositions are declarative. The only code that needs to be written is one line to start the whole app, e.g. this.$.cityinfoComposition.startApplication();

