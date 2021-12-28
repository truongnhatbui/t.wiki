Git is the most critical piece of software development. Organizations should focus on git to have a clarity on development of new features and fixing existing features or bugs.

There are many processes, techniques and methodologies to follow a Git process as per the business requirements of a software development team. Git workflow process is the most important of all the processes and strategies of any DevOps process. Choosing a right Git branching strategy is useful for efficient performance, outcome, delivery and collaboration of a software development team

TEAMS EFFECTED BY GIT STRATEGY

1. QA Team
2. Dev Team
3. Product Owner Team
4. DevOps Team
5. UX/UI Team
6. Management Team
7. Cloud Team
8. Platforms Team

Now, some might argue that why management team and product owner team gets effected by git strategy. The thing is that git strategy effects whole DevOps pipeline which in turn effects your software delivery mechanism, which effects your product owners and managers alike.

BEST GIT WORKFLOW STRATEGY

MASTER BRANCH

This is the main branch that is ideally same as what's deployed to production environment. Having master branch sync with code in production containers and servers helps platform teams dealing with code bugs, exceptions or issues in the code and request development team to fix observability issues.

STAGING BRANCH

This branch is used to do integration, end to end and regression testing. This can be also be used functional and non functional testing but primarily is used for automated testing of your software product.

QUALITY ASSURANCE (QA) BRANCH

This branch is primarily used for integration testing, code quality, security scanning, dependency scanning, vulnerabilities scan, other forms of testing, that is not done in staging branch.

FEATURE BRANCH

These branches are used by (n) number of developers to work on the project code and make modifications, additions based upon tasks or features they are assigned or are working on. Most of the development work is down within these feature branches and they get merged to higher environments after different checkpoints are passed.

HOTFIX BRANCH

This branch is used to fix issues that occur in production environment and directly effects customers and users

EPIC BRANCH

This is generally a rare branch but is used for dealing with a big initiative or epics that are worked by multiple resources within a team to achieve a new feature.

IMAGE CREDIT & SOURCE

![Branching Strategy](https://miro.medium.com/max/2400/1*HpkFD3cLs5NB42gzZPCrxQ.png)