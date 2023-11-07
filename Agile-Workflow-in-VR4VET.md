# Code review and Pull Requests

When contributing, either by adding features as discussed and stated in one of the Milestones, or fixing an issue, one would have to make a pull request and wait for it to be reviewed either by someone who has already worked on the same feature or topic, or just someone who can merge it. Usually each contributing team has someone who can merge pull requests.
It is best to leave a PR open for at least a few hours if not a day before merging, unless it is a very small change (like slightly moving an object or changing a variable in the inspector.).

# Issues

Tasks are created as issues in the Github repository. Every intent to change code in the repository (e.g. to add features) starts by filing an issue for it. Do not start implementing something if there is no issue that tracks the task. To make things transparent, it is a good idea to communicate on a topic by commenting on the issue. If you want to work on an issue, you need to assign yourself to the issue so that others see that you currently work on it and to avoid that two people work on the same problem. In case you you get stuck on a task and do not want to continue on it, un-assign yourself again and leave a note as a comment that describes where to find your implementation, what its current state is and which insights you have gained while working on the issue. This will help other developers to pick up the work where you left it. However, if possible, try to finish tasks before starting new ones.

# Branches

After assigning yourself to the issue to develop the feature, you need to create a branch which is based on the develop branch. How you do this is up to you - you can create it using your Git client but there is also a button on each issue that can be used to generate the branch for you. The important part during the creation of the branch is that it should be based on the develop branch and not the master branch. Branches which introduce new features should have the prefix "features/" to group them. Implementations which are concerned with maintaining existing code can be given a "maintenance/" prefix. To indicate to which issue a branch belongs, you can start the name of the branch after the prefix with the issue's ID, followed by a short name of the issue. For instance, an issue with the ID 42 which states that a login solution should be implemented can be implemented on a branch "features/61-npc-intro-speech".

# Release a new version 

The version on the main branch is the live version that is actually delivered to customers. Therefore, the application should be in its best possible state when merging into main. The entire workflow with the feature branches and merge reviews should ensure that no low-quality code or half-finished features end up on the mainbranch.

To create a new release, create a release branch based on the develop branch. This branch freezes the feature set of the application for this release. After testing the overall state of the application on the release branch and further stabilizing the code, it can be merged both into the master branch and the develop branch.

# Release a new version of a package

As previously stated, the version on the main branch is the one which is meant to be delivered to customers, and thus must be finished from all points of view. 

The process of creating a release package goes like this:
* One should merge their changes (from their fork) into a package-relevant branch, [branch "tablet" for the tablet package](https://github.com/vr4vet/vr4vet/tree/tablet), et cetera for whatever other package one desires to update.

* As a general rule, the develop branch should be regularly updated with the current changes - after being built and tested for any major issues - When the changes are deemed complete enough for an official release of said individual package, they should be merged into main/master, as usual.

* After this, we export a [unitypackage](https://docs.unity3d.com/2018.1/Documentation/Manual/HOWTO-exportpackage.html) containing all the required data - which excludes any proprietary libraries, according to the individual case - and upload it to the [Releases page.](https://github.com/vr4vet/vr4vet/releases)
