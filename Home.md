# Welcome to the polymer-compo wiki!
**polymer-compo** is a framework to support declarative composition of applications from web components. In addition, it supports history management using pushState/popState. PolymerCompo is implemented using Polymer 1.0.

This page describes the key concepts behind **polymer-compo**, and its approach toward application composition.

**Google Polymer 1.0:** Polymer lets you build encapsulated, reusable elements that work just like HTML elements, to use in building web applications. Among its powerful features, Polymer 1.0 elements are: 
* Responsive to property and attribute changes
* Responsive to methods that manipulate its internal state.

These are fundamental in supporting declarative composition which is the goal of polymer-compo.

**Declarative Composition**: A web application consists of one or more views. **Polymer-compo**’s application composition approach involves composing such views to build up the application. Composition can be done declaratively which doesn’t involve writing JavaScript code. More importantly, key events and transitions are defined explicitly making the resulting apps easier to understand and robust.

**View Composition:** A view is any UI component that has a presence in a browser window. For example, an input element can be a view; a list of items is another view. Using polymer-compo, a view is composed into an app in the following way:
* a container for the composed view is defined in the application shell. In our example, the app simply defines an app logo, and a container for an input view called inputContainer. 
* a container is usually an HTML `<div></div>` element.
* the resulting app has the Input View bound to the container.

<img src="https://github.com/chungvle/polymer-compo/wiki/images/ViewComposition.PNG" align="left" width="500" alt="View Composition Illustration" style="clear: both">
<p style="clear:both"/>
**Declarative Composition using State/Event/Transition**: Composition is defined using States, Events, and Transitions.
* a view is rendered by a component which is any Polymer custom element with an interface
* a component is encapsulated by a State providing an interface to the input params, output params and views supported by the components

<img src="https://github.com/chungvle/polymer-compo/wiki/images/InputState.PNG" align="left" width="400" alt="Input State Illustration">

