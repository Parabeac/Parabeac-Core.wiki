# Getting Started Community & Contributor Guide

Thank you for checking out our community & contributor docs! There are many ways for contributors to help out. This is the root document for learning about the ways you can help Parabeac-Core & how we reward contributors for their work. To start, it's important to understand why we open-sourced and why we need the help. 

We are group of Flutter developers that became very frustrated with the process between UI/UX design & development. So we started working on Parabeac-Core, but we quickly learned that if we wanted Parabeac-Core to provide high quality code that dev teams can really use, we would need the contributions from every developer. If you've checked out the [Manifesto](https://github.com/Parabeac/Parabeac-Core/blob/stable/MANIFESTO.md), you'll learn that we are strong believers in the combined genius of the developer community because that will drive a powerful toolkit within the design to code space. We now strive to generate code indistinguishable from developer written code, we know we've done this when we pass a Turing test. ;)

If you're still interested in helping Parabeac-Core, here's a panaoramic of our community and a list of links to help however you'd like! :)

<Image of Panoramic>

* [Filing Issues & Feature Requests](https://github.com/Parabeac/Parabeac-Core/wiki/Filing-Issues)
* [Community](https://github.com/Parabeac/Parabeac-Core/wiki/Community.md)
  * [Discord](https://discord.com/invite/qUrghes)
  * [Twitter](https://twitter.com/Parabeac)
  * [Github](https://github.com/Parabeac/Parabeac-Core)
  * [Newsletter](http://eepurl.com/dnA7uX)
* [Subscribe to the Community Calendar](https://calendar.google.com/calendar/u/0?cid=Y19rNWh0NmFsczE2NHVma3AxcDFlNzVoNWpzOEBncm91cC5jYWxlbmRhci5nb29nbGUuY29t)
* [Host / Attend Events](https://github.com/Parabeac/Parabeac-Core/wiki/Host-Attend-Events)
* [Contributing Code + Documentation](https://github.com/Parabeac/Parabeac-Core/wiki/Contributing-Code.md)
  * Writing Features
  * [Bug Triaging](https://github.com/Parabeac/Parabeac-Core/wiki/Bug-Triaging)
  * Documentation
  * Writing Testing
* [Parabeac Nest](https://parabeac.com) - If you are a user of Parabeac Nest, we have a seperate [Feature Request Board](https://parabeac.canny.io) where you can contribute suggestions for Nest.
* [Subscribe to Newsletter](http://eepurl.com/dnA7uX)
* [Content Creation + Collaboration](https://github.com/Parabeac/Parabeac-Core/wiki/Content-Creation-Collaboration)
   * [Case Studies](https://github.com/Parabeac/Parabeac-Core/wiki/Case-Studies)
* DEV SWAG!
//////// Delete everything past this.

The Roadmap:
* Introduction to contribution
* What you can do
* Filing Issues
* Triage (coming soon)
* Pull Requests
* Community 


## Introduction To Contribution

If you’re new to contributing, or just open source in general, you may have a few questions like “Why should I contribute”, “where do I start”, and “what can I do”. Open source projects are the backbone of the developer world with hundreds of projects being maintained and built by a community of open source developers. As a contributor you can help these projects grow and expand by helping out in a number of ways. This gives you, the contributor, the ability to expand the tools you already use, meet people with the same interests as you, and even find mentors/mentor those around you. So what can you do?

## What you can do

One of the biggest questions you might ask is what can I do? Well against popular belief writing code isn’t the only way you can contribute. Things like helping write documentation, helping maintain community, and even being a Parabeac Advocate in your area count as contribution. Although some of the work within Parabeac Core is very technical, we’re happy to take on any help we can when moving the project forward. Here are some examples of things outside the realm of programming that you can do to contribute:

* **Writing Documentation:** With a project as technical as Parabeac Core theres a need to keep our documentation up to date and accurate. From API docs(we don’t have any yet, so this would be awesome) to developer docs to designer docs all of these sources of information need to be aligned and up to date to make sure we communicate the details of Parabeac Core the best we can. 

* **Maintaining Community:** Open Source projects are at their core, community driven initiatives and with that helping maintain and keep a thriving community is super important to the success and growth of Parabeac Core. By answering questions, helping others, and just being a beacon of positivity in our community you’re contributing in one of the most valuable ways possible.

* **Being an Advocate:** Advocating and Repping Parabeac in other communities is one of the best ways to help grow the team and reach that we have. Hosting Events, sharing our content, and being the face of Parabeac wherever you are is a great way to contribute to the project. 

## Filing Issues

One of the best ways you can help within Parabeac Core is by filing issues. Issues can be anything from ideas for new features to bug reports as they help us identify the different areas and ways we can improve Parabeac Core. We organize our issues by label, project, and milestones. Labels allow us to categorize our issues based on area of relevance, urgency, and importance. Projects are how we organize the different groups of tasks around similar goals, i.e. Figma Support or Adding Windows Functionality. Milestones on the other hand help us identify the work we want to accomplish within a given period of time. We set our milestones monthly and try to plan out our workload as far in advance as possible. 

## Working on Issues

When looking to contribute there are a few simple steps you can follow to make sure the work you do is prioritized and beneficial to Parabeac-Core. The following Process is how we manage the contribution flow here at Parabeac:

1. Fork the Repository on Github.
2. Check the issues section on Github to see if an issue has already been made for the work to be completed:
* If it has, reach out to whoever was assigned said issue or, if that issue is not assigned to anyone contact us in the #dev_questions or #parabeac_hackers channels on our [Discord](https://discord.com/invite/qUrghes) to discuss taking the issue.
* If it has not, verify that the work is non-trivial and then create an issue on our Github issues section, make sure to reach out to the Team on [Discord](https://discord.com/invite/qUrghes) if this issue is pressing. You can put the tag proposal on the work you’re trying to do to help us identify and help with prioritization.
3. Create a branch off of the dev branch (if the issue is non-breaking) or the stable branch (if the issue is breaking) within your fork of the repo and implement your changes. Make sure to reach out to someone with the “Team” Role on our [Discord](https://discord.com/invite/qUrghes) to discuss your changes or ideas if you have any questions.
4. Make sure the tests pass. We have a set of both integration and unit tests created to insure that changes made to the Parabeac Core Repository are stable and consistent with the rest of the project. With this in mind if you're adding new code or changing things you'll likely need to add a new test to accommodate your changes. When your asking yourself "Do I need to write a test for this" the answer will almost always be a yes.
5. Submit this branch to the repo as a Pull Request.
6. Undergo code review. These reviews usually take the form of comments either on the PR on GitHub or within the Parabeac Core [Discord](https://discord.com/invite/qUrghes). More often than not a Parabeac Team Member or Committer will respond or comment to your PR within about 48 hours. If you haven’t heard from anyone by that time feel free to poke anyone on the Parabeac Team on our [Discord](https://discord.com/invite/qUrghes) (But especially our CEO @SiliconIvan).

Once you have the appropriate sign offs, your final reviewer should merge your code but if they haven’t feel free to merge it in.  

While following these steps should you have any issues don’t hesitate to reach out to anyone on Team Parabeac on our [Discord](https://discord.com/invite/qUrghes)

## Testing 

We prioritize keeping the tree clean and keeping releases stable above all else. Pushing out new features is great, but pushing out new features that also don't break existing features is even better. 

We have two separate forms of tests within our test suite: Unit Tests and Integration Tests. If you are writing in new functions and expanding on existing feature-sets you'll need to write the appropriate unit tests for your changes to ensure they aren't broken by later changes. If you're adding in new modules or adding entire feature-sets you'll need to not only write the unit tests for these features but also write integration tests between your module and and any modules it interacts with. For any help or further information please check out the #dev_questions channel on our [Discord](https://discord.com/invite/qUrghes).

**_Running the Test Suite:_**
To run the test suite for parabeac core you just need to run ```pub run test``` in the root directory of Parabeac core. However, if you also plan to test for Figma Files as well as sketch files you'll also need to add an environment variable called ```FIG_API_KEY``` to your environment with your API Key. Running the command ```export FIG_API_KEY = <key_here>``` in your terminal or adding that command to your .zshrc/.bashrc files will allow the testing harness to run all tests including those for Figma files as well. 

## Pull Requests

Pull Requests are how you bring the work you’ve done back into the Parabeac-Core codebase. By submitting a Pull Request (or PR) you’re able to merge the changes you've made on your own branch into either dev or stable(Depending on the work done). All PR’s must be reviewed before they can be merged into the codebase in order to ensure that the work being done follows our guidelines and does what it says it will. Code review is usually done within Github itself but in special cases with complex work we do recommend talking with the team directly in our [Discord](https://discord.com/invite/qUrghes). For Additional insight, check out or [Tree Hygiene](https://github.com/Parabeac/Parabeac-Core/wiki/Tree-Hygiene) Page on our Wiki!

## Contributing to the Community 

Parabeac-Core, like most open source projects, is driven by its community. We believe that our users and contributors are the ones who should be driving this project and that we’re just here to support the community with our resources. With this in mind we are always doing what we can to show our appreciation to our contributors and community members with things like Parabeac Feathers and exclusive Swag. If you’re one of the first 100 contributors you’ll receive an exclusive Parabeac First 100 T-shirt after contributing. Plus, if you’re active on our [Discord](https://discord.com/invite/qUrghes) you can earn Parabeac Feathers based on your contributions and activity to get even more swag for helping out. 

### Hopefully you found this guide helpful, if you have any feedback or questions please reach out to us on our [Discord](https://discord.com/invite/qUrghes)