[Main ](https://docs.docker.com/ee/dtr/)

DTR needs to be installed on a worker node that is being managed by UCP. You cannot install DTR on a standalone Docker Engine.


Before installing DTR:

When upgrading, upgrade UCP before DTR for each major version. For example, if you are upgrading four major versions, upgrade one major version at a time, first UCP, then DTR, and then repeat for the remaining three versions.
UCP should be installed or upgraded to the most recent version before an initial install of DTR.
Docker Engine should be updated to the most recent version before installing or updating UCP.

