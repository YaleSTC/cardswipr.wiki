##App Components
- "Person" is a connection to the Yale oracle database that has magnetic card-swipe id numbers. After swiping, it does the action `give_key` which creates a `student` object.
- "Role" model is just a connection to the Yale oracle database that determines who is an undergraduate or graduate student (we should remove this db connection dependency eventually, maybe replacing it with an API)
- "Setting" only contains the allowed_years (which we might remove for now)
- "Student" is the what lists the output of the card-swipe searches.
- "User" is a really barebones user database, only containing netid right now.

##App Workflow
###Phonebook lookup
1. A user goes to `distribution#phonebook`
2. Swipes card, submits the form to `distribution#phonebooklookup` 
3. Redirects to the Yale Phonebook lookup for that person (via netid)

###Distribute Keys
(needs to be renamed, like most of this app)

1. A user goes to `distribution#index`
2. Swipes card, submits the form to `distribution#lookup`. This looks up a `person` and creates a `student` out of them, which adds them to the master list of students who have been created (who have been swiped in)
3. App redirects back to `distribution#index`
