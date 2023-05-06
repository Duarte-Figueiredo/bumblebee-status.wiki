# issue nº 1 todoist
https://github.com/tobi-wan-kenobi/bumblebee-status/pull/967

## Issue Description and Requirements
There was a opportunity to implement a 3rd party interface with the reminder app todoist. The way the integration works is by showing how many actions the user has pending.

Purposed add-on: <br>
![image](https://user-images.githubusercontent.com/10255504/236619101-9c77272c-81af-44d5-9140-095ff305f537.png)

### Feature Documentation
```
Displays the nº of Todoist tasks that are due:

    * https://developer.todoist.com/rest/v2/#get-active-tasks

Uses `xdg-open` or `x-www-browser` to open web-pages.

Requires the following library:
    * requests

Errors:
    if the Todoist get active tasks query failed, the shown value is `n/a`

Parameters:
    * todoist.token: Todoist api token, you can get it in https://todoist.com/app/settings/integrations/developer.
    * todoist.filter: a filter statement defined by Todoist (https://todoist.com/help/articles/introduction-to-filters), eg: "!assigned to: others & (Overdue | due: today)"
```

There are 2 parameters available. 
The `token` is mandatory and it is used to authenticate the user when requesting user data from the Todoist api
The `filter` is an optional field that is used to configure which projects/labels/users that should be counted by the add-on 

## Changes to the source code
The changes were contained to only 5 files:
1. **bumblebee_status/modules/contrib/todoist.py**<br>
   Where the core of the changes are, and where the logic lives
2. **bumblebee_status/modules/contrib/wakatime.py**<br>
   removed incompatible python3.6 syntax from previous MR
3. **screenshots/todoist.png** <br>
   A screenshot for documentation purposes
4. **tests/modules/contrib/test_todoist.py**<br>
   Where the tests live
5. **themes/icons/awesome-fonts.json**<br>
   Setting up the todoist icon that will identify the add-on 


## Use case

```mermaid
flowchart LR
A[i3wm] -->|start| B(bumblebee-status)
B -->|run every 5 min| C(todoist.py)
C --> |http request| D[todoist rest api]
```
