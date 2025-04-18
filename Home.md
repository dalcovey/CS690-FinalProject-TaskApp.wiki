## Scenario
 _**Scenario: A Day in the Life of Maya**_

**Morning**

Maya checks her calendar to prepare for the upcoming neighborhood festival she’s organizing. She notices a meeting reminder with the food vendors but realizes she hasn’t confirmed all their participation yet. “Did I follow up with the bakery?” she wonders.

**Late Morning**

During a phone call with a volunteer, Maya jots down notes about the decoration supplies needed for the event. She realizes she already wrote similar notes last week but can’t find where she put them. “If I had one place to organize everything, this would be so much easier,” she mutters.

**Lunch**

At lunch, Maya talks to her friend Ravi, who’s managing a similar event in his neighborhood. “I use a tool to track my tasks, the budget, and the volunteers,” he says. Maya thinks it sounds helpful but feels most tools are too complicated for her small event.

**Afternoon**

Maya gets a call from a sponsor asking for an update on their booth location and setup. She flips through her notebook but can’t find the details. “I should’ve logged this somewhere,” she sighs, trying to recall the conversation.

**Evening**

As Maya reflects on the day, she feels excited about the festival but overwhelmed by all the moving parts. “If I had a simple system to track vendors, volunteers, and the schedule, I could focus more on making the event great,” she resolves.

## Business Requirements
Create a software to record vendors, volunteers, and schedule all in one place to allow more management time to be focused on event organizing.

## Use Cases
- UC1: Track vendors
  - FR1.1: The system shall allow users to add new vendors.
  - FR1.2: The system shall allow users to list all vendors.
  - FR1.3: The system shall allow users to remove vendors.
- UC2: Track volunteers
  - FR2.1: The system shall allow users to add new volunteers.
  - FR2.2: The system shall allow users to list all volunteers.
  - FR2.3: The system shall allow users to remove volunteers.
- UC3: Track schedule
  - FR3.1: The system shall allow users to add events with associated date and time.
  - FR3.2: The system shall allow users to list all events with their dates and times.
  - FR3.3: The system shall allow users to remove events.
### Non-Functional Requirements
- NFR1 (Usability): The CLI should provide clear prompts, help commands, and user-friendly messages.
- NFR2 (Performance): All CRUD operations (create/read/update/delete) should respond within 1 second.
- NFR3 (Reliability): The application should not crash on invalid input; all errors should be handled gracefully.
## Constraints
- Must use dotnet 8.0.
- Application must be a console project.
