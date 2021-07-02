This repository contains a copy of the latest IOHK-managed service configurations, with a small 
transformation to use directories as the only network identifier, to better suit building an 
image with a single network configuration. It's intended to be added as a [git 
submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules), to be used within build steps from 
local source. A nightly [workflow](.github/workflows/refresh-configurations.yaml) commits
changes to the `master` branch.