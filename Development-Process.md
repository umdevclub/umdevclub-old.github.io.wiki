# Development Process

This wiki page will give you a basic understanding and flow of the development process we wish to implement for this project. If you have any questions, comments, or concerns please contact one of the project owners and we will do our best to address it for you.  

### Step 1:
Pick up your ticket! Go to Projects -> Development and grab the top item in the queue that matches the following requirements. 
Acceptable work items:
Contain a user store - Basic "As X I want Y/To do Z/..."
Contain detailed acceptance criteria - "For this ticket to pass you must cut an orange in half" ... Is a bad example. There are several ways you can approach this ticket that may not be intended. Accceptance criteria MUST detail the requirments for it to pass. -Orange cut if half vertically, Peel is still on, etc. etc.

If the top ticket does not meet those basic requirements contact a PM and move on the the next item.  

### Step 2:
Create a new branch, off of master, with the name of your ticket ex. DCV1-0000 would be the first branch name.  

### Step 3: 
We can start developing... right? This depends on the type of ticket you had just picked up. If the ticket you have is implementing a story it is encouraged to create regression/g-unit tests before starting. If you are doing a bug fix for a public function IT IS MANDATORY TO WRITE TESTS. (Test-Driven-Development)  

###Step 4: 
Development! This part you guys have got. Implement the actual contents of your ticket! Easy! It is encouraged to get code reviews all throughout the dev stage - not just at the pull request.  

### Step 5:
 Ticket is implemented... hopefully. Have you *THOROUGHLY* tested the item? We do not have a "formal QA process" this is the step to ensure your ticket is 100% implemented and tested. Nothing gets merged into master that YOU are not 100% confident in.  

Basic testing:
UI Change - Is everything visually appealing? Are there any "glitches" as part of your changes? If it's an input field is there validation constraints and did you do negative testing on it?

Code Change - Is it a public function - did you write unit tests? If it's a private function did you/could of you created a regression around the scenario it get's triggered?

### Step 6: 
We are almost ready to do our pull request. Before doing so make some screen shots of your changes if anything is visual. If there isn't visual changes spend some time writing up what you did an why.  

### Step 7: Pull request! -Kenny write up here