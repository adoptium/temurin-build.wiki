The Adoptium community aligns its development and processes using the "Agile" methodology, the following summarizes the current guidelines on the Agile practices being used:

* Community work is tracked within "Quarterly" Adoptium "github Projects", which are broken down into 2 week planned iterations : [Adoptium Plans](https://github.com/orgs/adoptium/projects?query=is%3Aopen)
* Issues that have not been planned for a given quarterly project yet are added to the [Adoptium Backlog](https://github.com/orgs/adoptium/projects/37) project. Issues are then moved from the backlog into a quarterly plan when that work is planned or commenced.
* Epics vs Sub-tasks/Issues:
  * When creating new large items (Epics), the title should include the prefix "EPIC: ...", and the description should include a checkbox list of the broken down "sub-tasks" that are known at that time, these can be added/changed later if needed. Github will then track the completion of those sub-tasks for the epic as a whole.
  * The epic sub-tasks initially can be just the checkbox description, but at a later stage each should have an issue created to encompass the work.
  * Epics are not themselves planned into an iteration, only it's sub-task/issues
  * Epics do not have story points, only it's sub-task/issues have story points
* Issue sizings:
  * "Story Points" are used for sizing Issues (not Epics):
    * 1 point is roughly "1 day"
    * Minimum granularity is "0.5 story points"
    * Sizing can be updated/corrected when needed
  * Issues should represent sized work that will fit within a 2 week iteration, ie.Maximum 10 points. If it is larger than this, it should be broken down into more issues.
* Epic and Issue "Types": These should be categorized into the following:
  * **Feature**: An "enhancement" or planned change or update
  * **Non-Feature-Critical**: A "Critical" issue, that typically needs fixing asap, and was not typically planned, eg.build break, node disk space issue, test job failure
  * **Non-Feature-Debt**: An issue, that typically is not urgent, but is something that was not planned, eg.testcase X needs fixing, windows C runtime needs updating to latest version
