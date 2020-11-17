# Tree Hygiene
This page is designed to give additional information on the details of what we do to keep things clean and organized on Parabeac Core. 
The Main Points are:
* Process
* Branches
* Pull Requests
* Code Review  

As always if there are any questions, comments, or feedback please reach out to us on our [Discord](https://discord.com/invite/qUrghes).

## Process
1. Fork the Repository on Github.
2. Check the issues section on Github to see if an issue has already been made for the work to be completed:  
  a. If it has, reach out to whoever was assigned said issue or, if that issue is not assigned to anyone contact us in the #dev_questions or 
     #parabeac_hackers channels on our Discord to discuss taking the issue.  
  b. If it has not, verify that the work is non-trivial and then create an issue on our Github issues section, make sure to reach out to the 
     Team on Discord if this issue is pressing. You can put the tag proposal on the work you’re trying to do to help us identify and help with 
     prioritization. 
3. Create a branch off of the `dev` branch (if the issue is non-breaking) or the stable branch (if the issue is breaking) within your fork of the repo and implement your changes. Make sure to reach out to someone with the “Team” Role on our discord to discuss your changes or ideas if you have any questions.
4. Make sure the tests pass. We have a set of both integration and unit tests created to insure that changes made to the Parabeac Core Repository are stable and consistent with the rest of the project. With this in mind if you're adding new code or changing things you'll likely need to add a new test to accommodate your changes. When your asking yourself "Do I need to write a test for this" the answer will almost always be a yes.   
5. Submit this branch to the repo as a Pull Request. 

6. Undergo code review. These reviews usually take the form of comments either on the PR on GitHub or within the Parabeac Core discord. More often than not a Parabeac Team Member or Committer will respond or comment to your PR within about 48 hours. If you haven’t heard from anyone by that time feel free to poke anyone on the Parabeac Team on our Discord (But especially our CEO @SiliconIvan). 

7. Once you have the appropriate sign offs, your final reviewer should merge your code but if they haven’t feel free to merge it in. 

## Testing 

We prioritize keeping the tree clean and keeping releases stable above all else. Pushing out new features is great, but pushing out new features that also don't break existing features is even better. 

We have two separate forms of tests within our test suite: Unit Tests and Integration Tests. If you are writing in new functions and expanding on existing feature-sets you'll need to write the appropriate unit tests for your changes to ensure they aren't broken by later changes. If you're adding in new modules or adding entire feature-sets you'll need to not only write the unit tests for these features but also write integration tests between your module and and any modules it interacts with. For any help or further information please check out the #dev_questions channel on our [Discord](https://discord.com/invite/qUrghes).

**_Running the Test Suite:_**
To run the test suite for parabeac core you just need to run ```pub run test``` in the root directory of Parabeac core. However, if you also plan to test for Figma Files as well as sketch files you'll also need to add an environment variable called ```FIG_API_KEY``` to your environment with your API Key. Running the command ```export FIG_API_KEY = <key_here>``` in your terminal or adding that command to your .zshrc/.bashrc files will allow the testing harness to run all tests including those for Figma files as well. 

## Branches

The Main Branches include:

* **Stable**: This is the primary branch to be used with production environments and for that reason will only hold release versions of the codebase.  
* **Dev**: This is the primary branch to be used for all forms of development. It will only be branched off of master and can only be merged into Release Branches. 

The following 3 branch types may be created:

* HotFix
* Feature Development
* Release

### Hotfix: 
These Branches are our highest priority branches and hold work that is usually breaking or needs to get merged in ASAP. 

Branches From: `Stable`

Must Merge Into: `Stable` and `Dev`

Naming Conventions:`Hotfix-<critical change>`  

### Feature Development:
These Branches are our most common for overall development, they branch off and merge to Dev as they include all the work being done during the development phase of a release.

Branches From: `Dev`

Must Merge Into: `Dev` 

Naming Conventions: `feat-<feature name>`

### Release:
These branches serve as the final frontier between development and stable, they hold all the completed work to be tested and verified before making its way into the real world. 

Branches From: `Dev`

Must Merge Into: `Dev` and `Stable`

Naming Conventions: `release-<release number>`


## Pull Requests

All pull requests should be done from one of the 3 suitable branch types listed above into the corresponding branches listed in their descriptions. PR’s must be reviewed before merging. All PR’s must be reviewed by at least one person with either the Team Role or the Committer Role on the Parabeac Discord and by at least 2 people total. At the moment we don’t have anyone with the committer role but keep an eye out as we’ll be assigning that role as we move forward. 

## Code Review

### How to request a review:
1. To request a code review simply create a PR and list the appropriate reviewers. If you’re having a hard time getting someone to review, feel free to reach out in either the #dev_questions or #parabeac_hackers chat and someone with the Team role will get back to you as soon as we can. 
2. How to review someones code:
3. Code Reviewers serve as the final test for code that’s about to be brought into PBCore. For that reason when reviewing someones code make sure to keep the following in mind:
4. Make sure you’re familiar with the problem being solved. Make sure to really think about what this code is trying to do and keep your mind open about the big picture. Take a mental step back.
5. Have we exhausted all options, are we doing this the best way, or even in a good way. How can we make this better.
6. Are things implemented correctly or have we considered if this is the best way to implement the work thats being done. Are we using the best design patterns and data structures. Will this incur technical debt in the long run. 
7. Does this meet our style guidelines and standards found here. If not is there are logical reason for this and does it make sense.
8. Is it testable/have we tested everything thoroughly. Are all the boxes checked in regards to testing. 
9. Are there any issues with formatting or other trivial areas like Indenting.
10. Is everything included in these changes licensed correctly.
11. Is the code commented and is the documentation additions, should they exist, that are associated with the changes thorough and detailed. 

Only once these have been met and you, the reviewer, are confident in the code and believe it is ready to go make sure to leave a comment saying “Looks good to me” or LGTM along with an approval using the GitHub approval system. If the code you’re reviewing is too much feel free to hand it off to someone else or reach out for additional help from other contributors. 

Comments left by reviewers should always be with the intent of addressing something or providing constructive feedback. If there is something that could be done better but may not be pressing feel free to add “This shouldn’t block this PR but:”. This allows the author to either consider adjusting the changes or add a TODO to the changes where appropriate. 

Keep in mind that only when you can verify completely that the code should you give the LGTM sign off. Make sure the code is thoroughly tested, as in all of the tests pass, and that you’re completely confident that everything within the changes is up to par. It's important to note that once you’ve signed off you share the responsibility of these changes with the author. If you were able to review the code and give your approval although you did not fully understand all components or dependencies for said changes you can also leave “Rubber Stamp Looks good to me” or RSLGTM on the comment. This will give additional insight if the PR needs to be reviewed again or if issues occur. 

