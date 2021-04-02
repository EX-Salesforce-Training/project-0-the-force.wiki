# Monday 3/29
### Alex
* teams assigned - began thinking about potential data models
### Moises
* Gained valuable understanding of salesforce and how I can utilize the resources available in trailhead etc. 
* did research on methodologies and how to utilize agile frameworks
### Dominic
* Began Revature training process.
* Introduced to ScrumBan methodology.
### Tyler
* Caught up to speed about Salesforce and Revature
### Nate
* 
# Tuesday 3/30
### Alex
* I was assigned as team lead and scrum master for the week of 3/29 to 4/2.
* I began trying to flesh out my data model as well as researching common Salesforce model implementation patterns.
### Moises
* decided which business i wanted to model and began the ERD
### Dominic
* Began working on Project 0
* Developed Project 0 ERD.
### Tyler
* Learned background material to prepare for completion of project 0
### Nate
* Created Kanban cards with checklist for steps
* Began creating ERD
# Wednesday 3/31
### Alex
* Verified that all team members have completed ERD and have begun implementation
* Discussed any roadblocks that have emerged - personal roadblock of needing to rework elements of data model
* Set personal goal of getting data model v1 completely finished and ~50% of implementation by SOD 4/1
### Moises
* Finished ERD and began looking at standard objects on my org to see what i can adjust and what needs to be custom
### Dominic
* Continued to work on Project 0.
* Created custom objects according to ERD.
* Defined relationships between objects. 
### Tyler
* Completed ERD
### Nate
* Created objects in accordance with ERD
* Roadblock: some standard objects unavailable for playgrounds such as locations
# Thursday 4/01
### Alex
* Following morning scrum & conversations with management decided to reexamine our team's process & commitment to both Kanban and daily scrum notes
* At this juncture I have completed 2 of 4 checklist items on my data modeling - all objects either modified or created and most relationships defined
* Still to be completed by tomorrow morning - FINISH IMPLEMENTATION OF DATA MODEL - relationships completed and all fields defined
* Will need to at least define the broader structure and role hierarchies of potential users - implementation would be great but will have to see how much time allows for
### Moises
* Finished implementing my objects and relationships but still need to place fields of various types. 
### Dominic
* Continued to work on Project 0.
* Created custom fields for custom objects.
* Began implementing security features.
### Tyler
* Fleshed out fields and relationships with regards to ERD and implementation of data model
### Nate
* Began implementing security by roles.
* Roadblock: Only one salesforce license is available in playground, causing issues with implementing roles.
* Began recreating roles and users to take this into account. 
### Roadblocks
* Playgrounds only give one actual "Salesforce" license, so only one user can take on "standard user" roles at a time. This can be circumvented by deactivating users you aren't using. Other profile types like "standard platform user" will not allow users any useful access to the org.

# Friday 4/02
### Alex
* Completed redesign of ERD with assistance of team
* Roadblock - Had considerable uncertainty regarding some of the relationships between objects - was able to resolve through assistance of team and 
    mgmt - at this point though project behind schedule
* Roadblock - is it possible to have records in one object auto-populate as the options in a picklist field for another object?
### Moises
* Basically finished the Implementation of my ERD onto my salesforce org, reviewed my fields/relationships to make sure it all made sense and the records contained all the data that pertains to them as well as started beginning stages of security implementation (profiles, permission sets, roles, users)
### Dominic
* Created new template for tracking notes in the GitHub repo Wiki.
### Tyler
* Created user roles and associated hierarchy to begin access control. Continued working on implementation of ERD.
### Nate
* Continued implementing security, recreated roles to use salesforce licenses. Still causes issues with implementation.
* Roadblock: Master-detail relationship restrictions. Cannot make a queue that uses detail records. 
* Begun refactoring object with relationship restrictions that inhibit use. 