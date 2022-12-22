## The tools

We simply use git, without any add-on or additional software (such as git-flow)

## The branches

### Main

In this branch, we push the latest changes from the dev branch, as a way to indicate the latest release. Nothing should be pushed directly and should only get pull requests. The exception applies to the README file

### Dev 

Current status of the build. Should function in a similar way as main : avoid pushing directly on it, favor pull requests from feature branches. While on main, those are a rule, here they are more of a guideline. 

### Feature

Individual branches for every feature to be implemented. One is free to manage those branches as they see fit. There is no personal branch for development. 

## Restrictions

Currently, there are no restrictions implemented on the branches. It us up to the developer to be careful not to do the wrong thing.