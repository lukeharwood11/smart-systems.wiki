Goal: Design/build a multi-room, multi-person example of project.

## Questions to Answer
- When would events be global?
- How about individualized events?
- How do we determine who's home?
- When is clarification required? (Audio input/predictions)
- When do we train the model? How?
- Are we taking explicit data collection (asking input from user)?
  - When? How?
  - What info is relative?
  - Main means of "getting to know you"?
- How do we distinguish between a rule and a trend?
  - How do we treat them differently?

## Core concepts
### Distinction between intent

_Explicit Intent_
> Intentions are stated clearly in a manner in which no information is left out for the model to determine the proper action to proceed with.

_Implicit Intent_
> Intentions are stated clearly in a manner in which some information must be implied based on the context of the situation.

_Probable Intent_
> Intentions are not stated (rather instead they are probable) and the information is most likely implied based on the context of the situation.

### What is a trigger?

_Trigger_
> _Any_ event that requires an action by the model


## Separation of concerns
Separate processes will manage their own responsibilities and communicate only required information to the other processes.


