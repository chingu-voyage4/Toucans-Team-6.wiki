_Content on this page is based on [the chingu voyage-wiki](https://github.com/Chingu-cohorts/voyage-wiki/wiki/ProjSetup-Git-Workflow), with very few modifications._

***

## Working / Development / Master Branch Workflow

### Git Branches

We're using a three level hierarchy of branches.

- *_working branches_*: Individual branches created by each developer when
they are working on changes and bug fixes. We'll use five (5) branch types:
bug, feature, fix, refactor and style; after the type comes the name e.g feature/course-review.
- development: Everyone works on their tasks in working branches, which are then pulled into this branch. All code pulled here must be tested and undergo peer review as part of the PR process.
- master: Code from the development branch will be merged into master once the project tasks are completed and code is bug-free. Our landing page will be hosted from this branch.

### The Workflow

![Git Workflow](https://github.com/Chingu-cohorts/voyage-wiki/blob/development/images/Git%20Workflow.png)

1. Once the skeletal repo is built in GitHub team members will clone it to their individual computers. Working branches are created for specific features and tasks (like bug fixes) you will be called upon to perform.
2. All normal development activities occur on team members individual computers. Commits should be frequent and each commit should have a discrete, atomic purpose.
3. Changes should be frequently pushed to the working branch on GitHub that matches the one on individual computers. This ensures that if a computer is lost, stolen, or malfunctions your work will still be available to the rest of the team.
4. From time-to-time you may need to pull working branches to your individual computer. For example, when you are helping another team member with one of their tasks.
5. A pull Request (PR) should be created to merge code from individual working branches into the development branch. For a PR to be accepted and code merged, 

   - it must satisfy the coding standards
   - all merge conflicts should have been resolved
   - it must have been reviewed and approved by at least two team members
6. When all work is merged into the development branch, it must be thoroughly tested and a Pull Request created for merging into the master branch.
7. Once the PR to the master branch has been completed we are ready to deploy.