# Finding Issues to Work
All open issues are listed on our project board : [https://github.com/inst-support-eng/panda-pto/projects/1](https://github.com/inst-support-eng/panda-pto/projects/1)
* Issues un-assigned and listed in the the `To Do` on the project board are open for working. 
* If you feel like you can work an issue in `To Do` or can help with an issue that in `In Progress` but is assigned to another member, please ping them asking them before starting work

# Working Issues
After assigning yourself an issue move the issue to `In Progress`.
### Milestone issues 
The milestone _should_ have its own branch posted in the milestone notes, if not / or you have the first issue regarding the milestone, create a new branch with the naming convention of `new_branch_name` and post it as well as the lead contributor on the milestone.

For more information see [Milestones](https://github.com/inst-support-eng/panda-pto/wiki/Milestones)
### Non- Milestone issues 
Each issue should be assigned a Milestone. If the issue does not have a Milestone please ping the project owner to see where it should be located. If the issue is not part of a Milestone the naming of the branch should be `issue_number` for ease of auditing issues and commits/ branches

## Commits for Issues
When you have completed work on an issue, be sure to link the commit / branch to the issue, and create a pull request for the issue. 

For more information see [Submitting Pull Requests](https://github.com/inst-support-eng/panda-pto/wiki/Submitting-Pull-Requests)

## Code Styling
_Legacy code is slowly be migrated as needed when touching old files for new features / bug fixes._

* Formatting for ruby should reflect what is in the rubocop.yml file, as well as following [RuboCop documentation](https://github.com/rubocop-hq/ruby-style-guide)
* Javascript should follow [AirBnB's styleguide](https://github.com/airbnb/javascript)
* Methods / functions/ classes should be accompanied by code comments, explaining what the code does and why it is present. This should also be included for non-obvious code.

For any suggestions on styling for readability please reach out to @BlinkVonDoom or @merchang
