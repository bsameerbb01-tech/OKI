GAINSCO Git User Guide
This guide describes a proposed Git workflow for Azure Repos. Use your repository’s branch names, permissions and approval rules when applying the examples.
Git basics
Git records changes to files as commits. When you clone a repository, you get a local copy of the project and its history. Create a branch for your work, commit the changes locally and push the branch to Azure Repos. A pull request (PR) lets the team review those changes before they merge.
GitFlow
GitFlow separates release work from new development. Once the team creates a release branch, it can fix issues there while developers continue to merge new features into develop.
Choosing a branch
Match branch names exactly, including capitalization. The examples use Main and develop. If a fix affects an active release, confirm the target branch with the Dev Lead.
Example branch	Start from	Purpose and merge target
feature/123-quote-date	develop	Implement one change and open a PR into develop.
develop	Shared branch	Combine reviewed features for the next release.
release/4.0	develop	Stabilize the release. Merge into Main, tag the approved commit and bring the fixes back to develop.
Main	Shared branch	Track released code and approved hotfixes.
hotfix/456-quote-date	Main	Fix a production issue. Merge into Main and apply the fix to develop and any affected release branches.
Example for work item 123
A quote form accepts an end date earlier than the start date. Create feature/123-quote-date from develop, add a date check and test both valid and invalid dates. Open a PR back to develop and include the test results.
GitFlow branching model    /    Git command reference
Team structure and responsibilities
One person may cover several roles. For each PR, choose a reviewer other than the author. Confirm who has permission to complete the merge on the target branch.
Role	Responsibilities
Developer	Write and test the change. Open the PR, link the work item and include test results. Address review comments and fix failed checks.
Reviewer	Check the code against the work item and review the test results. Approve the PR or explain what needs to change.
Development Lead
(Dev Lead)	Confirm the target branch, assign a reviewer and assess the impact on other components. Resolve technical issues and merge approved PRs into develop when authorized.
Development Manager
(Dev Manager)	Arrange backup reviewers and coordinate teams when a release is at risk. Route policy exceptions to the person authorized to decide them.
Repository Owner	Maintain branch policies and permissions. Investigate missing or stalled checks.
Security Team	Assess suspected credential exposure, coordinate revocation or rotation and advise on disputed security findings.
Release Manager	Coordinate the production release and review PRs into Main when release approval is required.
Branch protection in Azure Repos
Open the PR’s Overview tab to see which approvals, linked work items, comments and builds still need attention. A new commit may trigger a build or require another review.
To inspect the rules, go to Repos → Branches, open the target branch’s menu and select Branch policies. Under Build validation, Automatic queues a build when you open or update a PR. Required means the build must pass before you can complete the PR.
Azure Repos branch policies    /    PR triggers in Azure Repos
Opening and completing a pull request
1.	Push your branch. Follow the Git command reference on page 4. In Azure DevOps, select Repos → Pull requests → New pull request.
2.	Check the source and target. For work item 123, select feature/123-quote-date as the source and develop as the target. Check the Files tab for unrelated changes.
3.	Request review. Link the work item, describe the fix and include the test results. Choose an independent reviewer. If the Dev Lead wrote the change, ask another qualified reviewer.
4.	Address feedback. Push corrections to the same branch. Reply to reviewers, resolve outstanding comments and check the results for the latest commit.
5.	Complete the PR. Once the required reviews and checks pass, the authorized team member merges the change using the repository’s approved merge method. Verify the result on the target branch.
Example approval path. The Dev Lead completes PRs into develop. A PR into Main also requires the Release Manager’s approval. Check the target branch policy before using this arrangement.
Responding to failed PR checks
Check the failed task in the latest run. The examples below apply only when the corresponding check is configured for your PR.
Check	What to do next
Gitleaks secret scan	Never paste a flagged value into a comment or ticket. If it could be a real credential, alert the Security Team immediately and coordinate removal and rotation.
NuGet package audit (.NET)	Identify the affected package. If another package depends on it, check which update resolves the vulnerability. Update the dependency and rerun the tests.
Build or unit tests	Start with the first error in the log. Reproduce it locally, correct the cause and verify that the affected tests ran and passed.
SonarQube quality gate	Open the quality gate result and review the failed condition. Fix the issue or ask the reviewer to assess a disputed finding.
If a check is missing or stalled, see whether the PR is still a draft. For an active PR, send the Dev Lead the PR link, commit ID and check name. The Repository Owner can then investigate.
Git command reference
The commands below use work item 123. Replace REPOSITORY_URL, YOUR_NAME and WORK_EMAIL with your own values. Use the branch names and file paths from your project.
Clone the repository and check your commit identity
Commands	What to verify
git clone "REPOSITORY_URL" quote-app
cd quote-app	Copy the URL from Repos → Files → Clone. Keep credentials out of the URL. Clone only once.
git config user.name
git config user.email	Check the name and email Git will record on your commits.
git config user.name "YOUR_NAME"
git config user.email "WORK_EMAIL"	If either value is missing or incorrect, set it in this repository and check it again.
Create the branch, review the changes and push
Step	Commands
1. Check for local edits and locate origin/develop.	git status
git fetch origin --prune
git branch -r
2. Create the feature branch.	git switch -c feature/123-quote-date --no-track origin/develop
3. Edit and test the change. Review the files before and after staging.	git status
git diff
git add src/Quote.cs tests/QuoteTests.cs
git diff --staged
4. Commit and push the branch.	git commit -m "123 Validate quote dates"
git push -u origin feature/123-quote-date
Before committing, check that the staged changes contain only the intended files. After the first push, open the PR. For later edits, commit the changes and run git push on the same branch.
Git configuration
Release branches and hotfixes
Confirm the branch with the Dev Lead. Use the existing branch if one is already open. Otherwise, use the release or hotfix commands below. After testing your changes, push them and open a PR into Main.
Step	Commands
Create a release branch	git fetch origin --prune
git switch -c release/4.0 --no-track origin/develop
git push -u origin release/4.0
Create a hotfix branch	git fetch origin --prune
git switch -c hotfix/456-quote-date --no-track origin/Main
git push -u origin hotfix/456-quote-date
Tag the approved release commit	git fetch origin
git show --no-patch RELEASE_COMMIT
git tag -a v4.0 -m "Release 4.0" RELEASE_COMMIT
git push origin v4.0
After the merge into Main, open a PR to bring the relevant fixes back to develop. Apply hotfixes to any affected release branches as well.
Before tagging, replace RELEASE_COMMIT with the approved commit ID on Main and verify it with git show. Only the designated person should publish the tag. Use your team’s naming convention. The example uses v4.0.
Common Git issues
Situation	Action
Wrong file staged	Run git restore --staged src/Quote.cs to keep your edits and remove the file from the next commit.
Target branch has new commits	If your team uses merges, start with a clean working tree.
Run git fetch origin. Then use the matching command.
Feature branch  git merge origin/develop
Hotfix branch  git merge origin/Main
Run the tests again before pushing.
Merge conflict	Resolve the conflicts and stage the corrected files.
Run git merge --continue to finish, then retest and push.
To cancel the merge, run git merge --abort.
Create a branch    /    Resolve a merge    /    Unstage a file    /    Tag a release
