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
  * Link the project to the GitHub repository
  * Add any other relevant links to the project sidebar
  * Add client logo to project
* Create a new project in Basecamp & invite relevant team members (including client team members)

## Sprint setup

We use [sprints](https://www.atlassian.com/agile/scrum/sprints) to organize our work. This is how sprints should be set up:

* Our preferred sprint length is 2 weeks. This should be configured as a due date in order to socialize the deadline amongst the project team.
* Each sprint should have the following administrative tickets created for time tracking purposes.
  * `Project Management: Sprint #`: Used to track work not directly related to an existing ticket, such as meetings.
  * `Deployment: Sprint #`: Used to track time spent on deployments, as well as any manual deployment steps specific to this deployment.
* If a previous sprint was active, that sprint should be set to `Complete`. Both the `Project Management` & `Deployment` tickets should be closed. Any open tickets should be moved into the next sprint.
* The project lead should assign an estimate to each ticket (in hours). This is used for planning purposes, as well as to set expectations with the assigned developer.
* The project lead should assign each ticket in the sprint to a developer based on that developers capacity & the estimates developed in the previous step.


## Ticketing workflow

Each ticket will be assigned an estimate (in hours) upon creation. Use tempo to record this estimate.

Every project that Adapt USA works on will follow the same ticketing flow + use the same Jira configuration. This will reduce context switching between projects.

- All new tickets go into the backlog initially
- There is always 1 active sprint
    - For active projects, our default sprint length is 2 weeks (though this can be adapted based on need)
    - Use the tools that Jira provides for scheduling a sprint start + end date
    - For maintenance projects, we can leave an active sprint open indefinitely
- At the end of a sprint, any open issues get bumped into the next sprint
- Developers should treat the comment section of a ticket as a work log. It's important for us to have a history of the thinking, rationale, and context behind each issue. This historical record will be helpful to us in the future if we ever need to figure out why we did something a certain way. It will also help us to maintain transparency with the client and amongst our own team members. Working with a distributed team requires a certain level of trust, so seeing an active ticket thread lets us survey a given project easily, even if we aren't actively involved.
- Tickets in the active sprint are organized into swim lanes. Those are:
    - Todo (where tickets sit that have not been started yet)
    - In Progress (actively being worked on by a developer)
    - Internal Review (catch all for code review + internal QA)
    - Done (merged into develop branch)
- The project lead will manage ticket creation, setting up the sprint + assigning issues to devs

## Development workflow

- When dev begins working on a ticket, they move it from "ToDo" lane into "In progress"
- Any and all communication related to a ticket goes in the comment section for that ticket. If there are manual deployment steps, these should be documented in the ticket and the lead developer should be tagged (via @) so that they are aware. Manual deployment steps should be moved into the deployment ticket for that sprint by the project lead.
- Once dev is finished with a ticket, she moves it into "Internal Review" lane, creates a PR against the develop branch and assigns the PR to the project lead
    - We should have a field on each Jira ticket to link to a specific PR. This field should allow for multiple links as issues sometimes require multiple PRs
    - In the PR, we should have testing steps defined, as well as anything to be aware of. I can take what Savas does and tweak to my liking.
- Project lead conducts code review + QA. Any and all feedback related to a PR is done in GitHub using the built-in review tools.
- If the issue needs further work, the PR is assigned back to the developer, and the ticket is moved back into "In Progress" in Jira. This cycle repeats until the PR is merged to develop
- Once PR is merged to develop, project lead moves the ticket into the "done" lane
- Each night, an automated deployment is made to the dev environment from the develop branch. This ensures that we always have an environment with latest updates available for QA or client review
- On the last day of the sprint, a release branch is cut from develop + deployed to stage for client review.
- At this point, any further work to the release is done on the release branch.
- Once the release is approved by the client, we begin the final deployment process
    - Merge the release branch into develop + master branches
    - Tag the master branch with the sprint number
    - Push the master branch to production
    - Run through deployment steps
    - Add date + time of deployment to deployment ticket along with any important notes (issues encountered etc)
    - Close deployment ticket
    - Notify client of deployment
    - Move any open issues into the next sprint
    - Close out the current sprint and start the next one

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