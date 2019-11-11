tl;dr - see the [Pull Request template](https://github.com/inst-support-eng/panda-pto/blob/master/.github/pull_request_template.md)

Now that you have taken an issue and assigned it to yourself. You have updated the code base and are ready to have it merged to master, now what? 

## Code Styling 
Please see information covered in [Working With Issues: Code Styling](https://github.com/inst-support-eng/panda-pto/wiki/Working-with-Issues#code-styling).

New code can be rejected/ failed if it does not match the above styling.

## Pull Request description
* Mention the issue or milestone the PR is related to
* Give any information needed to help identify code changes 
* Provide information on _how_ to test the pull request (including manual tests, specs, or browser updates).
* If gems are added in the Pull Request add them to the PR description, with a brief of what the gem does. 
* Include any migration or schema changes, and why they are required. 

## Assignees and Reviewers on Pull Requests
In order for a request to be approved for merge it will need to be reviewed by at least 1 other contributor and will need to be assigned to either @BlinkVonDoom or @merchang to be merged.

**_note_** approval from reviewer does not mean the assignee will not request additional changed before accepting the Pull Request.

## Tests 
I know. Everyone hates tests, but they are necessary for preventing bugs.

When submitting a Pull Request rspecs and selenium tests are needed for new features and updated tests are needed for bug requests.

**_note_** any previous tests also need to pass to be considered a pass.

### Rspec
Rspecs should tests any logic, routing, controllers, libs or anything else needing to be validated by code execution. 
### Selenium 
Selenium tests should test any UI dependent features like button clicking, links, html / css appearing, or something performed through the user interface.
### Manual
Any additional tests that need to be ran manually should be included in the the noted of the Pull Request. 

## Updating the README.md
Any changes to the code that would change what is needed to set up Pando-PTO locally or needed to help run jobs or the such should be updated in the README as it is currently used as the installation and deploy guide.

## Deploy Instructions 
Any information needed for deploys should be added into the field as well.
