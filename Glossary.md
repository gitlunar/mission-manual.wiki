<p align="center">
  <img src="https://joinlunar.com/wp-content/uploads/2016/10/blue-red-dots.png" width="320px"/>
</p>

* ### Mission
  * "[**Missions**] are deliverables, and can be thought of as units of value. Tasks are things that must be done, in order to deliver the [**Missions**], and so tasks can be thought of as units of work." - Scrum: a Breathtakingly Brief and Agile Introduction
  * Often an individual feature, bug, or chore

* ### Defining Launched
  * Every task/feature/project needs to have a clear definition of what it means to be "launched" to avoid any confusion between team members. Confusion is caused when different members each have different definitions of what  it means for the task/feature/project to be completed.

* ### Backlog
  * All Missions that haven't been started yet. A story can be a bug fix, feature, documentation change, etc.
  * Ordered in priority. Missions near the top should be smaller, more broken down, and include estimates. Missions further down the list can be larger and more vague.

* ### Launch Control
  * Different columns that a mission can fall in. Each column contains it's own requirements for the state of the Mission
  * **Sprint Backlog**
    * Missions in this column have been decomposed and are ready to be worked on during the sprint.
    * All Missions in this column must be approved through the approval process as described in the Manual section of this manifesto
  * **In Progress**
    * The missions in this column are actively being worked on. At least one engineer is currently working on completing this mission
  * **Code Review**
    * All Missions in this column have an active pull request submitted and are currently awaiting review by another team member. 
    * Missions can go to QA or back to In Progress depending on the changes needed to be made after the code review is finished.
    * Missions in this column should contain a link to their respective pull request

  * **QA**
    * All Missions in this column are being QA's by the Mission Owner and testing team.
    * Missions in this column await feedback before moving on to the next column

  * **On Deck**
    * All Missions in this column are staged for release amongst other Missions that fall under the same version.
    * This column signifies completion

  * **Launched**
    * The Mission is completed and is live in production