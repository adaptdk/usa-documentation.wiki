This document defines the structure that all projects owned by Adapt USA should share. The goal is not to be rigid or overly prescriptive; individual projects can and should deviate from this structure as dictated by the project constraints. However, any deviation should be conscious and intentional.

This is a living document that will change as we learn and grow as an organization. Please submit pull requests liberally.

## Table of contents
* [Gathering Requirements](#gathering-requirements)
* [Project setup](#project-setup)
* [Sprint setup](#sprint-setup)
* [Ticketing workflow](#ticketing-workflow)
* [Development workflow](#development-workflow)
* [Time tracking](#time-tracking)
* [Client communication](#client-communication)
* [Tooling](#tooling)

## Gathering Requirements

This is a the first and arguably most critical part of the project life cycle. It is vital that we gather requirements precisely so that client expectations are lockstep with our own.

At the end of this phase, we should know the following:

* Broad context
  * What problem is the client facing?
  * How does this problem impact their business?
  * How has this problem been addressed in the past?
  * Who are the decision makers (stake holders) that we need to be aware of?
* Expectations
  * What is the desired end result (in detail)?
  * What is the project timeline?
  * What is driving the timeline?
  * What is the budget sensitivity?

Once detailed requirements are gathered from the client, they get recorded as one (or more) tickets in Jira.

## Project setup

When we begin a new project, the following infrastructure needs to be established in order for our workflows to function:

* Create a new repository on GitHub under the `adaptdk` organization.
  * Set team access as needed.
* [Setup](https://help.github.com/en/articles/creating-a-pull-request-template-for-your-repository) the [pull request template](https://github.com/adaptdk/usa-documentation/wiki/Default-Pull-Request-Template) in the project repository.
* Create a new project in Jira
  * Use the "Adapt USA project scheme 1.0" workflow
  * The active sprint board should have the following columns
    * To Do
    * In Progress
    * Internal Review
    * Done
  * The active sprint board should have the following Swimlanes
    * Development (JQL: `type != Administrative`)
    * Administrative (everything else)
  * Use the following defaults
    * Issue Type: Adapt USA Issue Type Scheme
    * Issue Layout: Adapt USA Default
    * Workflows: Adapt USA project scheme 1.0
    * Screens: Adapt USA Screen Scheme
    * Fields: Adapt USA Field Configuration
  * Link the project to the GitHub repository
  * Add any other relevant links to the project sidebar
  * Add client logo to project
* Create a new project in Basecamp & invite relevant team members (including client team members)

## Sprint setup

We use [sprints](https://www.atlassian.com/agile/scrum/sprints) to organize our work. This is how sprints should be set up:

* Our preferred sprint length is 2 weeks. This should be configured as a due date in order to socialize the deadline amongst the project team.
  * For maintenance projects, it is acceptable to leave a sprint open with no deadline. Maintenance projects typically do not have many active issues, so we do not need to open and close sprints needlessly.
* Each sprint should have the following administrative tickets created for time tracking purposes.
  * `Project Management: Sprint #`: Used to track work not directly related to an existing ticket, such as meetings.
  * `Deployment: Sprint #`: Used to track time spent on deployments, as well as any manual deployment steps specific to this deployment.
* If a previous sprint was active, that sprint should be set to `Complete`. Both the `Project Management` & `Deployment` tickets should be closed. Any open tickets should be moved into the next sprint.
* The project lead should assign an estimate to each ticket (in hours). This is used for planning purposes, as well as to set expectations with the assigned developer.
* The project lead should assign each ticket in the sprint to a developer based on that developers capacity & the estimates developed in the previous step.


## Ticketing workflow

Proper use of the ticketing system is especially important because we are a distributed team with different working hours.

Developers should treat the comment section of a ticket as historical record. It's important for us to have a history of the thinking, rationale, and context behind each issue. This will be helpful to us in the future if we ever need to figure out why we did something a certain way. It will also help us to maintain transparency with the client and among our own team members. As a developer decides on high level implementation details, they should be recorded in the ticket.

Each ticket should be assigned an estimate (in hours) by the project lead before it is assigned for implementation. **Important:** if the developer working the ticket does not agree with the estimate, it is their responsibility to communicate this to the project lead. In addition, if it becomes clear that the task will take longer than estimated, the implementing developer **must** socialize this to the project leader.

Tickets in the active sprint are organized into columns. Those are:
  * To Do: Where tickets sit that have not been started yet
  * In Progress: Actively being worked on by a developer
  * Internal Review: Catch all for code review + internal QA
  * Done: Merged into develop branch

## Development workflow

Our development workflow centers around the [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). You should be familiar with the general concepts before reading further.

* When a developer begins working on a ticket, they first move it from the `To Do` column into the `In Progress` column. This gives everyone on the team insight into the current state of the sprint.
* Any and all communication related to a ticket should be entered in the comment section for that ticket. Keeping communication organized is vital to our success.
* If there are manual deployment steps, these should be documented in the ticket and the lead developer should be tagged (via @). The project lead should then move the manual deployment steps into the deployment ticket for that sprint.
* Once the developer is finished with a ticket, she:
  * Moves the ticket into the `Internal Review` column
  * Creates a pull request (PR) against the `develop` branch
  * Fills out the PR template in Github
  * Assigns the PR to the project lead in Github
  * Adds a link to the PR in the "Pull Request" field of the Jira ticket
* Project lead conducts code review + QA. Any and all feedback related to a PR is done in GitHub using the built-in review tools.
* If the issue needs further work, the PR is assigned back to the developer, and the ticket is moved back into `In Progress` in Jira. This cycle repeats until the PR is merged to develop
* Once PR is merged to develop, project lead moves the ticket into the `Done` column
* Each night, an automated deployment is made to the dev environment from the develop branch. This ensures that we always have an environment with latest updates available for QA or client review
* On the last day of the sprint, a `release` branch is cut from `develop` branch + deployed to the stage environment for client review.
* At this point, any further changes to the release are made on the `release` branch.
* Once the release is approved by the client, we begin the final deployment process
  * Merge the release branch into develop + master branches
  * Tag the master branch with the sprint number
  * Push the master branch to production
  * Run through deployment steps
  * Add date + time of deployment to deployment ticket along with any important notes (issues encountered etc)
  * Close deployment ticket
  * Notify client of deployment
  * Move any open issues into the next sprint
  * Close out the current sprint and start the next one

## Time tracking

- All time should be logged to a specific ticket in tempo in real time. We need real time insight into how long each task is taking so that we can track budget.
- Recommended to use the [Tempo plugin for chrome](https://chrome.google.com/webstore/detail/tempo/nlpnopimcnncncmmjdijebhlmkfandpl?hl=en-US) to make time tracking easier

## Reporting

- We need to automate the creation of reports so that we can track the progress of each project. These reports should include:
    - Project # of hours for given sprint vs actual number of hours spent
    - How many tickets where completed

## Client communication

- We should strive to make client communication as visible as possible to everyone involved in the project. This communication is a historical record that we can use to justify our actions + decision making.
- As much as possible, we should be conducting client communication in Basecamp
- Non technical clients should not be granted access to Jira
- Technical clients that prefer a more hands on approach can be granted Jira access if needed

## Tooling

- Git repo: github
- Ticketing: Jira
- Time tracking: Jira (tempo)
- Client communication: Basecamp