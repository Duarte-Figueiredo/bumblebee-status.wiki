https://github.com/tobi-wan-kenobi/bumblebee-status/pull/968

## Issue Description and Requirements
In order to mimic the same behavior as the github module, I've update the gitlab module to have a state which will turn to warning if there is one or more notification detected

## Changes to the source code
1. bumblebee_status/modules/contrib/gitlab.py<br>
added `state` function to implement the warning state functionality 
2. tests/modules/contrib/test_gitlab.py<br>
added tests for the new warning state functionality