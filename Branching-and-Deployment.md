This repository is for the Repair Directory public facing client.  There is a separate repository [here](https://github.com/TheRestartProject/RepairDirectory) for the server and admin section.  These are typically deployed in parallel.

We are currently using a [Git Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) that is almost but not quite [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). We will most likely move to Git Flow proper, for consistency, and we want to make better use of releases and git-flow covers this.

`master` is always kept in a state that is ready for merging to production and pushing live.

# Development

## Features and non-urgent bugs

Features and bug fixes are worked on on branches, and submitted via pull requests.

### Internal

If you have write access to the repo.

- Developer creates a branch off of the `develop` branch.
- Naming
  - begins with the name of the story in Jira, e.g REP-1234, following by an underscore, following by short text reasonably indicative of which issue it relates to, in plain English.  
  - e.g. `REP-1346_safari-timepicker`
- Can push the branch to restarters.dev, and check out to that branch for someone to feature test
- Regularly (e.g. daily) merge develop in to the feature branch
- Once first round of dev is complete, a pull request is created against `develop` from the feature branch
  - Code review discussion takes place on the PR.
  - Review requested from relevant other dev
- When code review complete, merged in to the `develop` branch

### External

- via fork and pull request - see [Forking Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

## Urgent bugs

We use hotfix branches off of master for this.

- when done, merged into `master` and `develop`
- and push to production too, if critical

# Releases/Deployment

## Preparing the release
- changes completed and signed off in `develop` go into a release branch for the sprint
  - named `release/X.X.X`
  - this is created just before the end of the sprint, e.g. end of Monday before sprint finishes
  - only bug fixes and things related to release management done on this branch

```
git checkout develop
git pull
git checkout -b release/X.X.X
git push --set-upstream origin release/X.X.X
```

- when `release/X.X.X` branch is ready, merge it in to `master`
    - tag it with with the version number
    - then delete the `release/X.X.X` branch
    - master merged in to develop (to pick up any changes that were made only on the release branch)

```
git checkout master
git merge release/X.X.X
git tag -a vX.X.X -m "Tagging vX.X.X"
git push origin vX.X.X
git push origin master
```

## Pushing to production

### From local machine

This assumes you've already done something like:

git remote add live ssh://restarters/var/repo/repair-directory-nuxt.git

```
git checkout production
git merge master
git push live production
```

### On server

```
cd /var/repo/repair-directory-nuxt.git
npm run build
pm2 reload 0
```

### Smoke tests

Check that these pages load:
* https://map.restarters.net/ 
* https://map.restarters.net/?rd_region=Wales
* https://therestartproject.org/repairdirectory/
* https://www.nlwa.gov.uk/reducereuserecycle/reduceandreuse/repair-directory-and-services

On https://therestartproject.org/repairdirectory:
* Check the number of displayed businesses matches the number of businesses that are 'Published' in the back-end
* Check you can do a location/category search
* Clicking a business opens that businesses card
* Clicking the business website opens the business in a new tab
* Sharing and navigating to the shared link for a search loads the correct site and prefilters to those results
* Sharing and navigating to the business link loads the correct site and and shows the business in question

Back-end relates smoke tests are [here](https://github.com/TheRestartProject/RepairDirectory/wiki/Branching-and-Deployment#smoke-tests), but probably don't need running through if changes have only been made to the front-end.

## Tidying up

Make sure `develop` has latest changes from `master` for our new sprint:

```
git checkout develop
git merge master
```
