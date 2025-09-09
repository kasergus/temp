## Class diagram

### Purpose

This diagram shows class oriented approach to the design of project structure. It helps to understand how different part of project are interacting between each other. Also it makes understanding of a project much easier than read documentation about every component. Instead of reading a bunch of text - user can just watch at one (or probably more) class diagram(s).


### Content

Diagram has key classes (classes, which are important at current moment) and relations between them. There can be 1:1 relation (human has only one heart, and heart can belong to only one human at the same time), 1:N relation (apple can belong to only one tree, but one tree can have many apples), M:N relation (user can be subscribed to many channels, while channel can have many subscribers). These 2 components are main, but class diagram also has attributes and methods for each class. After each attribute diagram has type, and for methods usually 2 types: type of arguments and type of returning value.


### Examples

Class diagram can be useful at any situation where one needs understanding of project structure. For example for the new people in the project, or programmer which thinks "How parts of my program should be organized?". As an example of my diagram - I will take one from my previous project (monopoly game).

![classDiagram](../diagrams/classDiagram.jpg)

We will take part of that diagram - tile. As we can see - tiles are link array, it means that each tile has link to the next and previous tile. Instead of analyzing code and understanding the structure - we spend approximately 30 seconds for looking at one picture. That was an example of how class diagram can organize project structure.


## Object diagram

### Purpose

Object diagram shows which objects of classes will interact with each other at special scenario. Instead of showing global picture (like it does class diagram) - object diagram shows which objects exists and relation between them at current moment. We can use it to show what's going on more explicitly. Instead of whole code structure - this diagram helps us to understand what is happening at on a certain part of a code.

### Content

Instead of classes this diagram has objects. Relation are same, and also objects also have attributes, but instead of type - object diagram shows their values at the current moment.

### Example

Object diagram is useful when we need to understand what will happen at some moment (for example start of game). As an example I will take an object diagram from my another monopoly game project.

![objectDiagram](../diagrams/objectDiagram.svg)

Here we can understand that `userInterface` object of `Main` class has two objects of class `Dice`: `dice1` and `dice2`. Unlike in class diagram - we can see its values (`6` and `2`). Also we can see the names of each object, as well as sequence of these objects (we can clearly see sequence of cells in the board, which is impossible in the class diagram). Also we can see `player`, which has name `boris`, and it "stands" on the `board` (by other words, object `board` has object `boris`).


## Sequence diagram

### Purpose

If class diagram is a telescope, object diagram is binoculars, then sequence diagram is microscope. It shows interactions between 2 or 3 objects. Based on that diagram - we can clearly understand class methods or attributes.

### Content

This diagram has rectangles, which represents objects, and 2 or 3 (depending on object amount) vertical lines, which represents time flow. Horizontal lines is call methods (sometimes they are going with attributes), which represents object interactions.

### Example

Sequence diagram are useful when we need to understand a process of performing a certain action (for example how player makes its turn). As an example I will take an sequence diagram from my monopoly game project.

![sequenceDiagram](../diagrams/sequenceDiagram.svg)

Let's watch until `cellFreePropertyCase`. From this diagram we can understand that first `userInterface` object rolls dices, then gets players position and then call the player, and player move itself using value from dices (by setting its position), after that `userInterface` gets player position and checks if player reached start cell. It is harder than other diagrams, but I am sure it is much easier than debug code :)


## Use case diagram

### Purpose

If class diagram answer on question "how"" - use case diagram answer on question "what?". Use case diagram shows which clients has access to which functionality. It helps to understand which access give to which client and also shows points of interest for each client.

### Content

This diagram has use actors (clients), use cases (functionality) and relationships (shows which access to which functionality each client has). Also use cases can be connected with each other.

### Example

Use case diagram useful on the design stage, when we need to understand for example which roles needs to be in the project, and which main parts of project we should develop. For demonstration I will use diagram of internet shop system, which I made for an example.

![useCaseDiagram](../diagrams/useCaseDiagram.svg)

As we can see, some of use cases can belong to multiple actors.

## Activity diagram

### Purpose

While class, object and sequence diagram shows interactions/relations between classes/objects - activity diagram shows the logic of current process. It probably will not show which class or object is responsible for certain action, but it will show in which conditions and why this action happened.

### Content

This diagram has many different components, but main are initial node (start point, from which we should begin to follow process), decision (usually a branch, which controls activity flow direction), action (script or activity, which do something) and final node (end of a process). Also it has arrows, which connects nodes, actions and decisions and also shows activity flow direction. Also some diagrams can have signals (which shows input and output of an action), objects (elements of activity, which actions can modify), etc.

### Example

This diagram can be useful if we want to understand the logic of code. It is hard to cover every part of code using only one activity diagram, so usually it shows only one certain process, and initial node and final node usually are not start and end of code. As an example I wrote selection sort code and created activity diagram of it.

``` python
def selectionSort(mas):
  minIndex = 0
  while minIndex < len(mas):
    min = mas[minIndex]
    index = minIndex + 1
    while index < len(mas):
      current = mas[index]
      if (current <  min):
        mas[minIndex] = current
        mas[index] = min
        min = current
      index += 1
    minIndex += 1

mas = [5, 3, 2, 1, 7, 0, 10]
selectionSort(mas)
print(mas)
```

![activityDiagram](../diagrams/activityDiagram.svg)

I tried to provide the most understandable and easy example. As you can see, `Is j element < n element?` action has the same action for both of branches, and other actions, such as `Is j/n element last` in `no` branches call actions that was already executed before, because it is iteration. This was example of showing cycles using that diagram.
