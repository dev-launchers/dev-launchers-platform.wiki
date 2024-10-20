## Getting started

## Scope

This repository contains the code for all of the front end Dev Launchers applications. This includes:
* [IdeaSpace](https://github.com/dev-launchers/dev-launchers-platform/wiki/IdeaSpace)
* [Dev-Recruiters](https://github.com/dev-launchers/dev-launchers-platform/wiki/Dev-Recruiters)
* [Shared Components Library](https://github.com/dev-launchers/dev-launchers-platform/wiki/Shared-Components-Library)
* [User Profile](https://github.com/dev-launchers/dev-launchers-platform/wiki/User-Profile)
* [Legacy Website](https://github.com/dev-launchers/dev-launchers-platform/wiki/Legacy-Website-App)

## Organization

* All routing and links are handled with [NextJS](https://nextjs.org/)
* All projects export their relevant components from the `/pages` and `/components` directories
* The components within the `/pages` directories include the app root, and page wrappers with minimal code
* The app root should import the project theme and user data context from the shared components library
* The components within the `/components` directory should be broken into two categories which are represented as subdirectories: 1) modules and 2) common
  * Components in `/components/modules` are "one-offs", such as a section of a page that contains stateful data specific to that page
  * Components in `/components/common` are used on multiple pages or referenced from multiple places within the same page

## Using Shared Components

To view the existing portfolio of components, [click here](https://storybook.devlaunchers.org/?path=/docs/docs-iconography--page)!

You will need to import the component like so:

`import { atoms } from '@devlaunchers/components/src/components';`

Then you could access different atoms like so:

`<atoms.Box>`

`{/* inner content for the box would go here */}`

`</atoms.Box>`

## Development Processes

### Agile Framework

* All contributions to the repository are based on development tickets created by each team's product experts
* Developers are assigned or pick up these tasks voluntarily to achieve a specific result for the organization by contributing to this repository
* All pull requests should be merged after receiving 1 approval from another stakeholder who understands the entire scope of the change being made

### Development Branches

_A comprehensive guide may be found [here](https://devlaunchers.org/c/2023/03/21/contributing-to-our-monorepo-a-branching-and-pr-guide-for-devs/)_

* There are two branches shared between all teams: `master` (staging) and `release`
  * `master`  will deploy to a universal staging environment - https://staging.devlaunchers.org
  * `release` will deploy to production - https://devlaunchers.org
* All ***tech leads*** should keep their own development branch and rebase off of the `master`/staging branch often
  * The branch should be named like so: `development/<teamName>`
* For individual contributions to the platform:
  * Every developer should create a new branch based off their team's development branch
  * The branch should be named like so: `<teamName>/<nameForTask>`
* When the individual contribution has been implemented and tested locally, the developer should make a pull request to their team's development branch
  * Before merging, at least one "code owner" should approve the request
 * After each sprint All ***tech leads*** should merge `development/<teamName>` to `staging/<teamName>`
	 * This will trigger a deployment to a staging environment made specifically to the team
	 * contents of `staging/<teamName>` will be deployed to https://teamName.devlaunchers.org
	 * If your team wants to do A/B testing they can merge to `staging/<teamName>1` for the A test and `staging/<teamName>2` for the B one, changes will be deployed to https://teamName1.devlaunchers.org and https://teamName2.devlaunchers.org accordingly!

![image](https://github.com/dev-launchers/dev-launchers-platform/assets/27841994/0b1772db-90db-483d-8963-b8ead58f125b)

### Use enviroment variables

- How to use in staging and development.
* It is not possible to use the same scenario of enviroment variables in staging and development, so to test a feature is necessary to mock your secret (don't push the secrets to a remote branch).

- How to use in production.
* Follow the step by step on how to set a variable to use in production:

#### Step 1: Path to storage the secret

- Save the secret inside the repository https://github.com/dev-launchers/k8s-infra.
- With access to the repository, save the secret at tenants/base/{project_name}/secrets, where {project_name} is the name of the project that will use the secret.

#### Step 2: Encrypting the secret

- {Adding here how to encrypting the secret}
- Para: Follow the structure shown in this [example](https://github.com/dev-launchers/k8s-infra/blob/main/tenants/base/strapiv4/secrets/nodemailer.yaml) to store the secret. In this example, secrets like user and password are defined under stringData.

#### Step 3: Declaring the secrets

- Declare the secrets in the deployment.yaml file of your Kubernetes project.
- For example, in the strapiv4 project, you can use the following structure:
```
    - name: {ALIAS_NAME to use inside the project}
      valueFrom:
        secretKeyRef:
          name: {name of the secret file as declared in Step 1}
          key: {name of the specific secret}
```

#### Step 4: Using the secrets

- Use the following syntax to access environment variables within your project: env('ALIAS_NAME') (where 'ALIAS_NAME' is the name defined in Step 3).
