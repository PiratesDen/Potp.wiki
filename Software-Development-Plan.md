We are using a github repository with a master and develop branch to track our iterative development.  We will be utilizing the XP agile development plan with sprints lasting two weeks.  Sprints will take place as a branch off of develop.  Each members development branch can be identified as follows: <uname>Sprint<step> i.e. PiratesDenSprint1. There will be requirements provided by the customer that must be filtered into constraints, assumptions and requirements.  The list of requirements will then be broken down into "stories" and placed in a "backlog" with a corresponding "tag". All "Tags" will have the following format: POTP-# where # is a unique incremental number starting from zero.  Before the kickoff of any Sprint, the team will distribute stories evenly amonst developers based on each members projected, or expected, timeline for development over the two week iteration.  Once a "Story" has been completed, the developer will commit changes to the current branch in the following format: 
(1)reference of the "Story's" tag
(2)breif explanation of what was done
git commit -m"POTP-17 Fixed the onclick javascript action to allow the user to move polygons when the simulation is paused."

At the end of each "Sprint", members will merge their STABLE sprint branch back to the develop branch.  There will likely be merge conflicts at this point which is why it is imperative that the team is available for communication during this critical phase. We will keep track of all commits by appending the --no-ff flag to git merge.
Merge syntax is as follows:
Git Merge --no-ff PiratesDenSprint17

 