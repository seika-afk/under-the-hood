Problem Decomposition : 
	take a bigger problem , break it down , solve them independantly


> Design skills 


Greatest limitation  writing software is our ability to understand the systems we are creating


A approach to reduce complexity , is to encapsulate it 
so that programmers can work on a system without being exposed to all of its complexity at once.

This is called modular design

> Incremental design


```
read other people's code and match the patterns or red flags from here
```



```
It is easier to tell whether a design is simple than it is to create a simple design
```


Complexity is anything related to the structure of a software system that makes it hard to understand and modify the system

"understand and change"

> Complexity is more apparent to readers than writers.

### Symptoms

1. Change amplification : a seemingly simple change requires code modifications in many different places.smtg like ETC , DRY ,using config

2. cognitive load : refers to how much a developer needs to know in order to complete a task..**Sometimes an approach that requires more lines of code is actually simpler, because it reduces cognitive load**.Like how much a  dev needs to know (that will affect other changes) before he makes a change
3. Unknowns Unknowns : it is not obvious which pieces of code must be modified to complete a task,or what information a developer must have to carry out the task successfully




### Causes 

- Dependencies 
	- make dependency more obvious ,like config 
- Obscurity 
	- Obscurity occurs when important information is not obvious.
	- a bad variable name like . a,b
	- or lack of documentation about a parameter


> best way to reduce obscurity is by simplifying the system design 
> 	Finding design techniques that minimizes dependencies and obscurity


## Complexity is Incremental

"zero  tolerance " :

#### 3.1 Tactical Programming

In the tactical approach, your main focus is to get something working, such as a new feature or a bug fix.
However, tactical programming makes it nearly impossible to produce a good system design.

If you’re programming tactically, you’re trying to finish a task as quickly as possible.

As a result, planning for the future isn’t a priority.


Once you start down the tactical path, it’s difficult to change.

```
The tactical tornado is a prolific programmer who pumps out code far faster than others but works in a totally tactical fashion.
```

#### Strategic Programming

"your most important job as a developer is to facilitate those future extensions"
since
Most of the code in any system is written by extending the existing code base

Conversely, if you program tactically, you will finish your first projects 10–20% faster, but over time your development speed will slow as complexity accumulates




# Modules should be deep

### modular design

modules must know something about each other










