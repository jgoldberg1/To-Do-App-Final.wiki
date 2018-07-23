# My App Name
The app is a task manager with a focus on keeping track of deadlines.
## Audience
Everyone uses it, but especially students, as a way to keep track of due dates
​
## Experience
A user opens the app. They immediately come to the homepage, which is an at-a-glance of upcoming events and due dates. They can click on the icons of individual events to get a more in-depth view, or make a new event
​
# Technical
## Models
A calendar API will be used to power the calendar-view of assignments. 
​
## Views
Home View
Addition View
Detail View (sticker)
Detail View (calendar)

## Controllers
Home Sticker View Controller
Home Calendar View Controller
Detail View (sticker) controller
Detail View (calendar) controller
Addition View Controller

## Other
Helper Functions:
Function where it makes a new event and adds following info
- Assignment:
    - Name
    - Due date
    - Type
    - Notes about it
    - Urgency*
    - Estimated time to complete*
- Event
    - Name
    - Time beginning
    - Time ending
    - Type
    - Notes

Function that figures out how much time you have until a due date, generates timeframe for when to switch to gradually different colors, switches

I know there are more things I just can't think of them

# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- User Test Paper Prototype ----- Monday
- Build UI ----- Tuesday
  - Home View
  - Addition View (Due Date)
  - Addition View (Event)
  - Detail View (Due Date)
  - Detail View (Event
- Hook buttons up to actions, test them ------ Wednesday
- Write helper functions ------ Thursday
- Hook up helper functions to controllers ------ Friday
​
## Week 5 - Finish Features
- Debug ------ Monday
- Hook up Google Calendar API ------ Tuesday, Wednesday
- Make UI not look terrible ------ Thursday
- User Test Round 2 ------ Friday

​
## Week 6 - Polish
- Adjust UI to work w user input, debug ------ Monday
- Add non-MVP features ------ Tuesday, Wednesday
- Readjust UI to work w non-MVP features, debug, user test ------ Thursday
- Emergency extra time ------ Friday
- [...]
