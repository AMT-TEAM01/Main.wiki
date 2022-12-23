In this section, we describe the different technologies that were used, and why.

## Managing branches : No git flow 

We use a simple branch management, described in more details in the "Managing branches" wiki page. The reason we don't use git flow or something else, is that those tools introduced more problems than what they solved. For instance, git flow would create some very unusual merge conflicts that never happened with a more classical branch management strategy. 

It is true that we do need to use github to merge/delete branches, and that the workflow is probably slower compared to when we use the tools properly. But when not used properly, fixing the problems wastes a lot of time. We will make mistakes, forget to push all the branches manually, etc.

## Build, test, deploy

We use Maven for those purposes. It is a very standardized tool, and the current scope of the project doesn't require us to use a more specific tool. We also doubt that we will need more. 

The tests are using jUnit 5. The deployment is made using shade plugin, so all the dependencies are also downloaded. This allows the jar to run independently from the IDE.

## Docker registery

We use ghcr for storing our images. We chose this because all the collaborators of the micro-services have access to it with their github action and dont need another account like for example dockerhub. We choose to keep the visibility of the packages to private because there is a lot of new versions and not all of them are functionnal.
