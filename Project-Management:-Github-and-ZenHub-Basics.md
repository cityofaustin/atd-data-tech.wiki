The Data and Technology Services team is using [Github](https://github.com/) and [ZenHub](https://www.zenhub.com/) for agile project management. 

## Set up

1. [Create a Github account](https://github.com/join) if you don't have one already. 
2. Have someone on the DTS team add you to the [City of Austin](https://github.com/cityofaustin) organization and the [Transportation](https://github.com/orgs/cityofaustin/teams/transportation) team as a Maintainer. 
3. Add the [ZenHub extension](https://www.zenhub.com/extension) to your browser. 

## Repos

We organize our work into repositories. In a given repository: 

- The root directory stores version-controlled application code and assets
- The wiki contains documentation for end users and/or developers
- Issues are used to manage feature requests, bug reports, and all the work the project involves — stakeholder meetings, user research, testing, 

Most applications have their own repo, but there are three repos that we use to manage multiple projects and tasks: 

- **[atd-data-tech](https://github.com/cityofaustin/atd-data-tech)** — General DTS operations
- **[atd-amanda](https://github.com/cityofaustin/atd-amanda)** — Projects built on the [Amanda](https://github.com/cityofaustin/atd-amanda/wiki) platform
- **[atd-geospatial](https://github.com/cityofaustin/atd-geospatial)** — GIS and geodata projects

You can see a full list of our repos [here](https://github.com/orgs/cityofaustin/teams/transportation/repositories) and instructions for setting up new repositories [here](). 

## Issues

Tracking our work in issues not only helps us stay organized, it gives us data on where we're spending our time. To create an issue, click the green "New issue" button in the upper right on the _Issues_ page or our [Zenhub board](https://github.com/cityofaustin/atd-data-tech/blob/master/.github/settings.yml#workspaces/data--tech-services-5caf7dc6ecad11531cc418ef/board). 
![Screenshot of the Issues page with the "New issue" button circled. ](https://github.com/cityofaustin/atd-data-tech/blob/master/images/Create-new-issue.png?raw=true)

#### Assignees

An issue should be assigned to the person/people who will tackle it. This is important as it allows everyone to easily filter down to issues they are responsible for. 

#### Estimates

Estimates are how we track the level of effort of issues. It is useful for 

- Sprint planning to see when a person or team has too many issues (or too few!) issues assigned to them
- Stakeholder discussions when prioritizing features — being able to show stakeholders easily that we can accomplish, say, three small tasks, two medium, or one large 
- [Velocity tracking](https://www.zenhub.com/blog/track-your-speed-of-work-with-agile-velocity-charts/), which helps us predict the likelihood we can complete things by a given date

[This is a good article](https://help.zenhub.com/support/solutions/articles/43000010347-estimate-work-using-story-points) about the hows and whys of estimates with ZenHub. Note that we have chosen a kind of hybrid approach using very rough time estimates to assign points instead of precise time durations or fully-abstract relative story points. 

- **1** = minutes
- **2** = hours
- **3** = days
- **5** = weeks
- …Anything higher should be broken into an epic.

#### Epics

Epics are a powerful feature that ZenHub adds to Github. They allow you to group related tasks together and easily track them from one place. [Here is a solid guide to how they work](https://www.zenhub.com/blog/working-with-epics-in-github/). And [here is an example](https://github.com/cityofaustin/techstack/issues/1215) from another City of Austin project. 

For tasks that are ongoing such as a recurring meeting, it may help to create an epic and put the individual instances of the tasks inside it. [Here is an example](https://github.com/cityofaustin/atd-geospatial/issues/4) of that type of usage for a task performed for a customer on a regular basis. 

Epics do not need estimates assigned to them manually. Instead, the effort is represented by the total of all the story points in the issues the epic contains. 

In the end, epics can be used to group whatever makes sense for you and your collaborators. Some people prefer [issues with task lists inside them](https://github.com/cityofaustin/techstack/issues/616). That's fine as long as the issue doesn't end up needing more effort than we can represent in our [estimate scale](https://github.com/cityofaustin/atd-data-tech/wiki/Project-Management:-Github-and-ZenHub-Basics#estimates) for a single issue.

## Labels

You can apply labels when you're looking at an individual issue by clicking the "Labels" link on the righthand side. You can also add labels in bulk from the *Issues* page or [our ZenHub board](https://github.com/cityofaustin/atd-data-tech#workspaces/data--tech-services-5caf7dc6ecad11531cc418ef/board). We have a [standard list of labels](https://github.com/cityofaustin/atd-data-tech/wiki/Project-Management:-Standard-Github-Labels) that we add to each repo when it's [created](https://github.com/cityofaustin/atd-data-tech/wiki/Project-Management:-Creating-a-Repository). 

You don't need to add all the labels to an issue as soon as you make it — sometimes it's helpful just to make sure you're getting tasks or requests into issues quickly, such as during a meeting with stakeholders. But before issues are moved from the _New Issues_ pipeline _Backlog_ they should have the following labels: 

- _**Impact**_ or _**Need**_ - to designate priority; _Need_ referring to features or enhancements while _Impact_ applies more to bugs 
- Only one _**Team**_ -  Even when teams are working on the same thing, there should be separate issues for each that speak specifically to the work _they_ will do so. This allows them to be estimated independently and allows for the use of [dependencies](https://help.zenhub.com/support/solutions/articles/43000010349-create-github-issue-dependencies). For example, an issue for "Gather requirements for location lookup" for the PM team and "Implement location look up" for the Apps team instead of "Location lookup" assigned to both teams. The exception to this rule is a meeting — _Type: Meeting_ — where both teams will contribute the same amount of time/effort, or epics, which we don't assign estimates. 
- _**Type**_ - The type of request or task 
- _**Workgroup**_ — the customer we're serving 

⚠️ Labels are removed when issues are transferred between repos. So make sure to move an issue to the correct repo _before_ labeling up. 

#### _Project_ labels

Issues belonging to a particular project should be grouped with a _Project_ label so they can be easily filtered out for planning and reporting. When creating a new _Project_ label, use title case, add a brief description, and use the hex code `#007089`. 

![Screenshot of UI on the repo labels page where a new Project label is being added with the hex code #007089](https://github.com/cityofaustin/atd-data-tech/blob/master/images/Create-project-Github-label.png?raw=true?raw=true)

If a project spans multiple repos — for example a Knack application with a React frontend — create the labels in each repo and make sure they are exactly the same. Adding a label to an issue from the Zenhub board will create that label in that repo if it does not exist there already. 

### Bulk editing issues
_TO DO: Explain how to do stuff from the *Issues* page or [our ZenHub board](https://github.com/cityofaustin/atd-data-tech#workspaces/data--tech-services-5caf7dc6ecad11531cc418ef/board)._ 