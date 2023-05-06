https://github.com/tobi-wan-kenobi/bumblebee-status/pull/966

## Issue Description and Requirements
There was a opportunity to implement a 3rd party interface with the time tracker app Wakatime. The way the integration works is by showing how many hours the users has worked in a configurable time range.

Add-on UI:<br>
![image](https://user-images.githubusercontent.com/10255504/236619264-d0d7f3d9-a26d-4750-a93c-ff809ceaf182.png)


### Feature Documentation
```
Displays the WakaTime daily/weekly/monthly times:

    * https://wakatime.com/developers#stats

Uses `xdg-open` or `x-www-browser` to open web-pages.

Requires the following library:
    * requests

Errors:
    if the Wakatime status query failed, the shown value is `n/a`

Parameters:
    * wakatime.token: Wakatime secret api key, you can get it in https://wakatime.com/settings/account.
    * wakatime.range: Range of the output, default is "Today". Can be one of “Today”, “Yesterday”, “Last 7 Days”, “Last 7 Days from Yesterday”, “Last 14 Days”, “Last 30 Days”, “This Week”, “Last Week”, “This Month”, or “Last Month”.
    * wakatime.format: Format of the output, default is "digital"
        Valid inputs are:
          * "decimal" -> 1.37
          * "digital" -> 1:22
          * "seconds" -> 4931.29
          * "text" -> 1 hr 22 mins
          * "%H:%M:%S" -> 01:22:31 (or any other valid format)
```

## Changes to the source code
The changes were contained to only 5 files:
1. **bumblebee_status/modules/contrib/wakatime.py**<br>
   Where the core of the changes are, and where the logic lives
2. **screenshots/wakatime.png**<br>
   A screenshot for documentation purposes
3. **tests/modules/contrib/test_wakatime.py**<br>
   Where the tests live
4. **themes/icons/awesome-fonts.json**<br>
   Setting up the wakatime icon that will identify the add-on 


## Use case
```mermaid
flowchart LR
A[i3wm] -->|start| B(bumblebee-status)
B -->|run every 5 min| C(wakatime.py)
C --> |http request| D[wakatime rest api]
```
