Attendance: joshua, dinara, restia, huy, leon

Discussing notifications
- invitation has been implemented
- organizer cannot see who has accepted/rejected/other statuses yet

Geolocation
- you can grab location on sign in, thats fine
- organizers specifically can enable or disable geolocation for their event

Drawing system
- normal drawing system works
- still needs to implement redraw system, currently in progress

Admin
- ability to remove events/profiles/images needs to be worked on
- view notification logs also still needs to be worked on

**Device Identifier still needs to be implemented**
- anonymous auth was used by a team
- firebase automatically caches the info? maybe

Export as CSV is almost done

Project Breakdown:
- 50% user stories/demo
- 30% testing
- 20% uml/documentation/figma/whatever

Demo should go through the main action flows of each role
some examples
- entrant should browse and join events
- organizer should create event and roll that entrant
- admin should be able to find and delete that event

make sure figma is at least close to the final app, with the general button placements and same buttons

**Important Testing Stuff:**
- At least half of the user stories should be tested
- Ensure that some user stories are tested both whitebox and blackbox (such as creating an event in the frontend and backend)
  - Test if you can fill out the form is an example
- Have a comment showing which user story each test is working for
- Also maybe a quick description too if you have time