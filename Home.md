# Web Application Composition Using Polymer-compo
**[Polymer-compo](https://github.com/chungvle/polymer-compo)** is a set of custom elements designed to support declarative composition of applications from web components. In addition, **polymer-compo** supports history management using pushState/popState. **Polymer-compo** is implemented using Google Polymer 1.0.

This page describes key concepts behind **polymer-compo**, and its approach toward **application composition**.

**Google Polymer 1.0:** [Polymer](https://github.com/Polymer/polymer) lets you build encapsulated, reusable elements that work just like HTML elements, to use in building web applications. In addition, [Polymer](https://www.polymer-project.org/1.0/docs/devguide/feature-overview.html) elements are: 
* Responsive to property and attribute changes
* Responsive to methods that manipulate its internal state.

These are fundamental and necessary in supporting declarative composition which is the goal of polymer-compo. Furthermore, Google Polymer 1.0 comes with a rich and coherent collection of pre-built elements under the Material Design guidelines. Overall, Polymer is a powerful web component platform and is fun to work with.

**Declarative Composition**: A web application consists of one or more views. **Polymer-compo**’s application composition approach involves composing such views to build up the applications. Composition can be done declaratively which doesn’t involve writing JavaScript code. More importantly, key events and transitions are captured explicitly making the resulting apps easier to understand and robust.

**View Composition:** A view is any UI component that has a presence in a browser window. For example, an input element can be a view; a list of items is another view. As illustrated in Fig.1, a view is composed into an app in the following way:
* the application shell defines a container for the composed view. In our example, the app simply defines an app logo, and a container called inputContainer for the inputView . 
* a container is usually an HTML `<div></div>` element.
* the composition definition includes a state transition that responds to a specific event. When that event occurs, the transition to the state executes which causes inputView to be assigned to inputContainer.

<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig1ViewComposition.PNG" width="500" alt="Fig.1">
   
**Composition Definition**: the box “Composition Definition” in Fig.1 contains the definition of a state transition for a specific event. In this example, it is triggered by the Application Start Event. Fig.2.a illustrates the flow:
   
1. StartEvent listens to the Application Start Event; 
2. When that happens it fires up Input State Transition, and passes on the event values
3. Input State Transition takes the event values and sends them to the Input State. 
4. In addition, it assigns the view, i.e. inputView, to inputContainer.

<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig2aStartEventStateTransition.PNG" width="270" alt="Fig. 2.a">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig2bStartEventStateTransitionDefinition.PNG" width="400" alt="Fig. 2.b">
   
**Event**: plays a mediator role; it listens to changes in outputs from a State, or an application event, e.g. Application Start Event, and broadcasts an event when that happens. It defines
* target: a state or an application
* event values: the values it listens for changes and broadcasts.
   
Event is implemented by the element `<sc-event>`. The first element in Fig.2.b defines the event “startEvent”. 
   
**Transition**: listen to an Event, and executes transition to a State when the event happens. It defines:
* Events: the Events it listens to (it’s possible for a transition to listen to more than one event, but the majority of the cases, it only listens one event.)
* Transition to: the State to transition to
* Containers: the container and view mappings.
    
Transition is implemented by the element `<sc-transition>`. The second element in Fig.2.b defines the transition “inputStateTransition”. 


**State**: A State encapsulates a component which is any Polymer custom element with an an interface that provides access to the component’s:
* input params, 
* output params, and 
* views
   
State is implemented by the element `<sc-state>`. The third element in Fig.2.b defines the state “inputState”.

**Managing Multiple Views using State Manager**: In general, an application contains multiple views which are supported by a multitude of States, Events and Transitions. They are defined inside a State Manager.
   
**State Manager**: As illustrated in Fig.3.a, a State Manager defines all the Components, States, Events and Transitions needed for an application. A State Manager is defined within the context of a Composition, which provides an interface to start the application, and to handle history management. The simplest composition includes a state manager as described in Fig.3.b. In other cases, a composition might contain other compositions. 
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig3aStateManager.PNG" width="170" alt="Fig.3.a">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig3bStateManagerDefinition.PNG"  width="400" alt="Fig.3.b">
       
State Manager is implemented by the element `<sc-manager>`. In our example, it includes the definitions for startEvent and its state and transition. In addition, it also defines the remaining events, states and transitions which will be described below.
   
**A Composed Application with Multiple Views**: Let’s expand our example to include multiple views as shown in Fig.4.
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig4MultipleViews.PNG"  width="400" alt="Fig.4">
   
The application shell now defines three containers: Input Container, List Container and Detail Container. The composed application is filled with the corresponding views. In practice, this is a common application pattern. 
* The Input View prompts the user to enter a keyword. For example, an application providing information for City might prompt the user to enter a city name.
* The List View sends the input as a search term to some kind of web services to receive a list of results. Flickr and YouTube are good examples of this type of web services. The result is a list of meta data for pictures or video, respectively. When the user clicks on an item in the list, 
* The Detail View is rendered using the information provided in the item. In the case of Flickr, the Detail View renders a picture while Youtube would render a video player.
   
The ListState is introduced to add the ListView to the app. This is triggered by the Input Changed Event which is fired when an input is entered by the user into the Input View as shown in Fig.5.a. The Event, State and Transition for this event are shown in Fig.5.b.
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig5aInputSelectedEventStateTransition.PNG" width="290" alt="Fig.5.a">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig5bInputSelectedEventStateTransitionDefinition.PNG"  width="400" alt="Fig.5.b">

   
Finally, the DetailState is introduced to add the DetailView to the app. This is triggered by the user selecting an item in the list as illustrated in Fig.6.a. The corresponding Event and State Transition Definitions are shown in Fig.6.b.
   
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig6aItemSelectedEventStateTransition.PNG" width="290" alt="Fig.6.a">
<img src="https://github.com/chungvle/polymer-compo/wiki/images/Fig6bItemSelectedEventStateTransitionDefinition.PNG"  width="400" alt="Fig.6.b">
    
As described above, compositions are declarative. The only code that needs to be written is one line to start the whole app, e.g. this.$.cityinfoComposition.startApplication(), where cityinfoComposition is the main composition of the app.
   
**Demos**: [polymer-compo](https://github.com/chungvle/polymer-compo) provides three demos to showcase the multiple view composition described above. See the [README](https://github.com/chungvle/polymer-compo/blob/master/README.md) for details including how to run the demos.

**Implementation**: [polymer-compo](https://github.com/chungvle/polymer-compo) provides:
* An implementation of `<sc-event>`, `<sc-transition>`, `<sc-state>`, `<sc-manager>`, `<sc-composition>`, and related elements in the directory **state-composition**
* Components encapsulated by the states are in the directory **elements**
* Sample compositions are provided in the directory **compositions**
* Demos are in the directory **demo**.

