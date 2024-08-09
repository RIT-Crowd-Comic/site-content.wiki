## Work in Branches

Make sure you work and commit your changes in a branch other than the main branch. Give the branch a name that includes your name and a short descriptive title.
Ex. `name-feature-fix`

## Send PRs
After committing your code, you must create a pull request to get a second set of eyes to review and approve the changes before merging with the main branch. Other collaborators will either merge the request, provide feedback, request changes, or close the pull-request.

### Code Security
Pull-requests act as the protective barrier between an individual branch and the main branch. This provides an oversight mechanism and prevents any changes that would otherwise break the code.

### Reduce errors
Multiple collaborators reviewing the changes can help identify bugs, test code and find errors in the individual branch before the change is pushed to the main branch. This practice provides more efficient and secure code release.

### Transparency 
Code reviews can facilitate discussion about the code changes, give comments, suggest changes and answer any questions before the merge. This gives an opportunity for all parties to understand the newest changes before it is released.

## ESLint

ESLint is a configurable JavaScript linter that helps find and fix code errors. Problems that the linter can detect includes runtime errors, noncompliance to best practices, styling issues and other potential problems. This helps save time and effort from manually reviewing your code and catch bugs early on in the development.

## All Checks Must Pass Before Merging

To prevent errors and merge conflicts, all checks must pass before merging. This ensures the most recent changes are up to date with the main branch and prevents merge conflicts. You shouldn’t be able to push local changes until all checks are passed.

_Do not forcefully push the change if it fails the checks!_

## Use Lint to Check for Errors & Warnings

Before creating a pull-request, it is always good practice to use Lint in the Visual Studio Code to check for errors. Enter `npm run lint:fix` in the terminal to check your code.

Details regarding lint errors and warnings are also available on the PR checks where it provides potential areas of concern. You may rerun failed checks after making the suggested change or manually review and resolve the issue.

***

**Link to Back-End Repo:**
[crowd-comic-back-end](https://github.com/RIT-Crowd-Comic/crowd-comic-back-end/wiki)