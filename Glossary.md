Here we will explain a small set of vocabulary that we use to refer to certain parts or structures inside the customizer.

### State
A _state_ is a distinguishable mode or situation in which a computable system can be.

Usually these _states_ are abstracted as pairs, which are connected to each other using two opposite tasks. 

For example, having a program in our environment or not could be two opposite _states_.


### Property
Data that explicitly defines an **installed** _state_ and implicitly defines its opposite **uninstalled** state.


### Task
A _task_ is an action that has to be performed in order to go from one _state_ to another _state_ in a computable system. 

For example, having the folder `~/.customizer` or not could be our _state_. Then, we have the _task_ `create_customizer_folder()` which makes our system transitions from not having the folder to actually have it, and the task `remove_customizer_folder()` which makes us transition in the opposite way. 

Tasks are defined and understood as abstract entities that can (and must) be implemented in different ways depending on the system we are using, different privilege level, different set of available commands...


### Feature
A _Feature_ is a collection of heterogeneus _states_ that are usually interrelated in order to conform to a bigger asset, such as a program with its shortcuts, desktop launchers and environmental scripts.

These collection of _states_ are represented with a set of _properties_ that define explicitly an **installed** state and implicitly a **not installed** _state_ for each property.

To install or uninstall a _feature_ we need to set the _state_ of all of its _properties_ to the **installed** _state_. To do that, we need to execute the corresponding _tasks_ for each defined _property_ to transition to our desired _state_.


### Capability
A _capability_ is the faculty of the customizer to automatically execute _tasks_ to transition from one initial _state_ to another (installed or uninstalled) defined by _properties_ belonging to a _feature_.

For example, we can have the property `downloads=("github.com/AleixMT/Linux-Auto-Customizer/README.md")`. The existence of this property defines two states, one in which this file is not downloaded and another one in which is already downloaded. To perform the installation or uninstallation of this _feature_ we need to download or delete this file. Customizer automatically performs this process because it has this _capability_. 

If we want to define a new _feature_, we just need to declare _properties_ to that _feature_. Customizer interprets these _properties_ by automatically executing _tasks_ to reach the desired _states_ defined in the _properties_.


### API function
An API function is a function that implements the specification of a _task_. More or less each _property_ has associated two _API functions_: One to implement the transition to the **installed** state and another to implement the transition to the **uninstalled** state.