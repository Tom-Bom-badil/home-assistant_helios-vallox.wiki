
At first - thanks for supporting this project, much appreciated! To keep things clean and avoid chaos, please follow this simple branch workflow
if you want to help developing the integration further.

## Branch structure

<br/>

```mermaid

    %%{init: {"themeCSS": ".nodeLabel, .nodeLabel p, .edgeLabel, .edgeLabel p { font-size: 10px !important; line-height: 1.2 !important; background-color: transparent !important; } .labelBkg { background-color: transparent !important; } .edgeLabel rect { fill: transparent !important; opacity: 0 !important; } "}}%%

    flowchart TB

    main["<b>:main branch</b>
    Holds current release
    Locked - *NO* PR's!"]

    develop["<b>:develop branch</b>
    central mergepoint,
    development + beta code
    Fork from here!"]

    main ~~~ develop
    develop -.->|New release only:<br/>Fast Forward merging.| main

    develop_tom[":develop_tom
    working branch

    my changes go here"]

    develop_you["<b>:develop_you</b>
    your working branch
    (made from :develop)
    → your changes here ←"]

    develop_someone[":develop_someone
    working branch

    their changes go here"]

    develop_sometwo[":develop_sometwo
    working branch

    their changes go here"]

    develop <-.->|My changes| develop_tom
    develop <-.->|Your PR's| develop_you
    develop <-.->|Their PR's| develop_someone
    develop <-.->|Their PR's| develop_sometwo

    style main stroke:red,color:red
    style develop stroke:green,color:green
    style develop_you stroke:green,color:green
```

## Contributions: Getting ready, step-by-step

- **Fork this repository first**<br/>
  Please fork the repository and do your work in your own copy.

- **Create your own working branch**<br/>
  Create your branch based on `develop` (select develop branch, then create your
  own working branch from it).

      git checkout develop
      git pull
      git checkout -b develop_yourname

- **Start coding 🙂** <br/>

## Some simple guidelines

- **Keep your branch up to date**<br/>
  Before opening or updating a PR, please sync your branch with the latest
  `develop`.

- **Keep your branch focused**<br/>
  One topic per pull request is much easier to review than one huge mixed change.

- **Always create your pull request against `develop`**<br/>
  All new features, fixes and experiments must go into `develop` first. The
  `main` branch is configured to auto-reject direct PR's, as it's main task is
  to hold the code of the current release.

- **A short description helps a lot**<br/>
  Please briefly describe what you changed, why you changed it, and whether you
  already tested it.

- **Keep your pull requests editable**<br/>
  When opening the PR, keep **Allow edits by maintainers** enabled. This makes it
  much easier to help with small fixes, cleanup, merge conflicts, or targeting
  the right branch.

## The 'Developer Mode'

The local developer mode will offer the following features which are helpful during development. You do _NOT_ need to set it at all; but for some features, it makes development easier or even possible:

- The device selector will always show up on the dashboard, even if only one installed ventilation is found (default: hide when a single device only).
- All CO2 readings, calculations and controls will be made available, even if no sensors are detected (there are still values in those registers).
- All rH readings, calculations and controls will be made available, even if no sensors are detected (there are still values in those registers).
- The bus address of HA will be set to `#0x2D` (default for non-dev: `#0x2E`) to enable two or more integration instances (e.g. 1 production, 1 dev, both using the same ventilation device on the same bus).

### Dev mode until v2026.08

The developer mode is activated by manually creating the file `constants/local_dev.py`. Note that this file is automatically excluded from Github uploads / code pushes by using the `.gitignore` file. If you upload / manage the code by hand, please do _NOT_ upload this file to your Github repo:

```python
# custom_components/helios_vallox_ventilation/constants/local_dev.py

DEVELOPER_MODE = True
```

### Dev mode from v2026.09 onwards

The dev mode setting has been simplified and moved out of the main code of the integration.

Create a file `custom_components/helios_vallox_ventilation/_local_dev_overrides/__init__.py` (you will need to create the directory first), then copy/paste the following into it:

<details>
<summary>1 - Click here to show / hide the dev mode code</summary>

<br/>

```python
"""Local development overrides."""

from __future__ import annotations

import logging

from .. import api, select
from ..constants import BUS_ADDRESSES
from ..coordinator import HeliosCoordinator

DEVELOPER_MODE = True
_LOGGER_NAME = "HELIOS/VALLOX dev log"

# Set a different bus address to avoid collisions between dev/prod HA instances.
BUS_ADDRESSES["_HA"] = 0x2D

# Offer the full CO2 and rH functionality even if no sensors available.
# This will also create an additional log line on startup.
HeliosCoordinator._detect_capabilities = staticmethod(
    lambda _data: { "co2": True, "rh": True, }
)

# Always expose the Lovelace device selector on the example dashboard.
select._should_create_lovelace_select = lambda _hass: True
select.Helios_Vallox_UI_Select._developer_mode = True

# Always log re-reads, failed reads and the duration of each full read cycle.
api.log_debug_or_developer_info = (
    lambda logger, message, *args: logger.handle(
        logger.makeRecord(
            _LOGGER_NAME,
            logging.INFO,
            __file__,
            0,
            message,
            args,
            None,
        )
    )
)

```
</details>

<br/>

> [!IMPORTANT]
> Once you have created the file, add the following line to your `.gitignore` file - otherwise you will push the file to Github with your PR's:

```
**/_local_dev_overrides/
```

<br/>

**❤️ Once more: Thank you for contributing, much appreciated!!! :) ❤️**
