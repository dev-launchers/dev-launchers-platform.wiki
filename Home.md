## Dev Launchers Monorepo

* Collection of coding contributions across all teams at Dev Launchers
* All routing and links are handled with NextJS

## Project Scope

This repository contains the code for all of the front end dev launchers applications. This includes:
* [IdeaSpace](https://github.com/dev-launchers/dev-launchers-platform/wiki/IdeaSpace)
* [Dev-Recruiters](https://github.com/dev-launchers/dev-launchers-platform/wiki/Dev-Recruiters)
* [Shared Components Library](https://github.com/dev-launchers/dev-launchers-platform/wiki/Shared-Components-Library)
* [User Profile](https://github.com/dev-launchers/dev-launchers-platform/wiki/User-Profile)
* [Legacy Website](https://github.com/dev-launchers/dev-launchers-platform/wiki/Legacy-Website-App)

## Project Organization

* All projects export their relevant components from the /pages and /components directories
* The components within the /pages directories include the app root, and page wrappers with minimal code
* The app root should import the project theme and user data context
* The components within the /components directory should be broken into two categories: 1) modules and 2) common
* Modules refers to one-off components, such as a section of a page that contains stateful data specific to that page
* Common components refers to components which are used on multiple pages or referenced from multiple places within the same page

## Using the shared components library

You will need to import the component like so:

`import { atoms } from '@devlaunchers/components/src/components';`

Then you could access different atoms like so:

`<atoms.Box alignItems='center' justifyContent='space-between' width='100%'>

{/* inner content for the box would go here */}

</atoms.Box>`

## Development Processes

### Agile Framework

* All contributions to the repository are based on development tickets created by each team's product experts
* Developers are assigned or pick up these tasks voluntarily to achieve a specific result for the organization by contributing to this repository

### Development Branches

_A comprehensive guide may be found [here](https://devlaunchers.org/c/2023/03/21/contributing-to-our-monorepo-a-branching-and-pr-guide-for-devs/)_

* There are two branches shared between all teams: `staging` and `release`
* `staging` will deploy to https://staging.devlaunchers.org
* `release` will deploy to product-https://devlaunchers.org
* All development teams should keep their own development branch and rebase off of the staging branch often
* For individual contributions to the platform, a developer should create a new branch which references the scope of work in its name based off their team's development branch
* When the individual contribution has been implemented and tested locally, the developer should make a pull request to their team's development branch

![image](https://user-images.githubusercontent.com/43216378/230750123-738c9fae-ba0c-405a-bad3-6e8bca759ae4.png)
