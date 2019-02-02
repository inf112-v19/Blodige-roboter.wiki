# Pull request
Every change to the code is to be added as a pull request with at least one reviewer(who are not utvikler or tester). Pull request should be attached to already existing issues. When merging after a review, select the top most option. Pull reviewer is decided when the request is ready for review. Utvikler is responsible for getting a reviewer for the request.

## Branch name

Each branch that is related to one or several issue(s) should have the following naming conversion: `X-issue-name` where `XXX` is the issue number. and the `issue-name` is the title of the issue. Branch name does not have to be same as issue title, but should be descriptive of the issues.

For example a fictitious issue number 23 with the title "kill ze bugs" has the branc name `23-kill-ze-bugs`. 

# Issues
There exist two issue template, one standard and one for bug reports. They only exist for guidance. Issues are in a hierarchy. An issue thats in progress should have: 1 utvikler and 1 tester.
Issue hierachy:
 - Epic
    - Feature
        - User story
            - Task

An feature may not have any subissues. Subissues are only added when appropiate, this is to avoid to much bureaucracy. Only issues with feature tag should be in an iteration/milestone.

# Commits
Commits should be descriptive and code changes should be committed with other relevant changes. Formatting and refactoring changes should be kept as their own commits.

# Codestyle
Follow intellij formatting standard.

