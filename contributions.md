## Contributing / Branch Workflow

At first - thanks for helping with this project, much appreciated!

To keep things clean and avoid chaos, please follow this simple branch workflow:

<br/>

```mermaid
flowchart TB
    main[":main<br/>Current release<br/><red>Locked branch!</red>"]
    develop[":develop<br/>Central mergepoint<br/>Beta code"]

    subgraph branches[" "]
        direction LR
        develop_tom[":develop_tom<br/>working branch<br/>my changes here"]
        develop_wertzui[":develop_wertzui<br/>working branch<br/>changes here"]
        develop_someone[":develop_someone<br/>working branch<br/>changes here"]
        develop_you[":develop_you<br/>working branch<br/>your changes here"]
    end

    main ~~~ develop -.-> |PR's only accepted<br/>from develop|main
    develop <-.->|FF merge | develop_tom 
    develop <-.->|PR's | develop_wertzui
    develop <-.->|PR's | develop_someone
    develop <-.->|Your PR's | develop_you

    style branches stroke:grey
    style main stroke:red,color:red
    style develop_you stroke:green,color:green
```

<br/>

## Contributions: Step-by-step

- **Fork this repository first**<br/>
  Please fork the repository and do your work in your own copy.

- **Create your own working branch**<br/>
  Create your branch based on `develop` (select develop branch, then create your own working branch from it).

      git checkout develop
      git pull
      git checkout -b develop_yourname

- **Keep your branch up to date**<br/>
  Before opening or updating a PR, please sync your branch with the latest `develop`.

- **Always create your pull request against `develop`**<br/>
  All new features, fixes and experiments must go into `develop` first. The `main` branch is configured to auto-reject direct PR's.

- **Please enable editable pull requests**<br/>
  When opening the PR, keep **Allow edits by maintainers** enabled. This makes it much easier to help with small fixes, cleanup or merge conflicts.

- **Keep your branch focused**<br/>
  One topic per pull request is much easier to review than one huge mixed change.

- **Short description helps a lot**<br/>
  Please briefly describe what you changed, why you changed it, and whether you already tested it.

**And again: Thank you for contributing!!!**

## The 'Developer Mode'

The developer mode is activated by manually creating the file `constants/local_dev.py`. Note that this file is automatically excluded from Github uploads / code pushes by using the `.gitignore` file. If you upload / manage the code by hand, please do _NOT_ upload this file to your Github repo:

```python
# custom_components/helios_vallox_ventilation/constants/local_dev.py

DEVELOPER_MODE = True
```

It will offer the following features which are helpful during development:

- The device selector will always show up on the dashboard, even if only one installed device is found (default: hide when 1 device only).
- All CO2 readings, calculations and controls will be made available, even if no sensors are detected.
- All rH readings, calculations and controls will be made available, even if no sensors are detected.
- The bus address of HA will be set to #0x2D (default: #0x2E) to enable several integration instances on the same bus.
