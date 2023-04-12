### plugget commands
- install (import is in install requirements in PIP)
- uninstall
- list
- search (find)
- enable/disable (optional?)

todo
- export
- import 
- info / show
- upgrade

## Reference
### winget commands
<html>
<body>
<!--StartFragment-->

info | Displays metadata about the system (version numbers, architecture, log location, etc). Helpful for troubleshooting.
-- | --
install | Installs the specified application.
uninstall | Uninstalls the given package.
show | Displays details for the specified application.
source | Adds, removes, and updates the Windows Package Manager repositories accessed by the winget tool.
search | Searches for an application.
list | Display installed packages.
upgrade | Upgrades the given package.
hash | Generates the SHA256 hash for the installer.
validate | Validates a manifest file for submission to the Windows Package Manager repository.
settings | Open settings.
features | Shows the status of experimental features.
export | Exports a list of the installed packages.
import | Installs all the packages in a file.

<!--EndFragment-->
</body>
</html>

### choco
- [upgrade](https://docs.chocolatey.org/en-us/choco/commands/upgrade) - upgrades packages from various sources
- [unpackself](https://docs.chocolatey.org/en-us/choco/commands/unpackself) - re-installs Chocolatey base files
- [uninstall](https://docs.chocolatey.org/en-us/choco/commands/uninstall) - uninstalls a package
- [templates](https://docs.chocolatey.org/en-us/create/commands/templates) - get information about installed templates (alias for template)
- [template](https://docs.chocolatey.org/en-us/create/commands/template) - get information about installed templates 
- [synchronize](https://docs.chocolatey.org/en-us/choco/commands/synchronize) - synchronizes against system installed software - generates missing packages
- [sync](https://docs.chocolatey.org/en-us/choco/commands/sync) - synchronizes against system installed software - generates missing packages
- [support](https://docs.chocolatey.org/en-us/choco/commands/support) - provides support information
- [push](https://docs.chocolatey.org/en-us/create/commands/push) - pushes a compiled nupkg or intunewin file to a source
- [pin](https://docs.chocolatey.org/en-us/choco/commands/pin) - suppress upgrades for a package
- [pack](https://docs.chocolatey.org/en-us/create/commands/pack) - packages nuspec, scripts, and other Chocolatey package resources into a nupkg file
- [outdated](https://docs.chocolatey.org/en-us/choco/commands/outdated) - retrieves packages that are outdated. Similar to upgrade all --noop
- [optimize](https://docs.chocolatey.org/en-us/choco/commands/optimize) - optimizes installation, reducing space usage
- [new](https://docs.chocolatey.org/en-us/create/commands/new) - generates files necessary for a chocolatey package from a template
- [list](https://docs.chocolatey.org/en-us/choco/commands/list) - lists remote or local packages
- [search](https://docs.chocolatey.org/en-us/choco/commands/search) - searches remote or local packages (alias for list)
- [find](https://docs.chocolatey.org/en-us/choco/commands/find) - searches remote or local packages (alias for search)
- [install](https://docs.chocolatey.org/en-us/choco/commands/install) - installs packages from various sources
- [info](https://docs.chocolatey.org/en-us/choco/commands/info) - retrieves package information. Shorthand for choco search pkgname --exact --verbose
- [help](https://docs.chocolatey.org/en-us/choco/commands/help) - displays top level help information for choco
- [features](https://docs.chocolatey.org/en-us/choco/commands/features) - view and configure choco features (alias for feature)
- [feature](https://docs.chocolatey.org/en-us/choco/commands/feature) - view and configure choco features
- [export](https://docs.chocolatey.org/en-us/choco/commands/export) - exports list of currently installed packages
- [download](https://docs.chocolatey.org/en-us/choco/commands/download) - downloads packages - optionally internalizing all remote resources
- [convert](https://docs.chocolatey.org/en-us/create/commands/convert) - converts packages from one type to another type
- [config](https://docs.chocolatey.org/en-us/choco/commands/config) - Retrieve and configure config file settings

source
- [sources](https://docs.chocolatey.org/en-us/choco/commands/sources) - view and configure default sources (alias for source)
- [source](https://docs.chocolatey.org/en-us/choco/commands/source)  - view and configure default sources
- [setapikey](https://docs.chocolatey.org/en-us/choco/commands/setapikey) - retrieves, saves or deletes an apikey for a particular source (alias for apikey)
- [apikey](https://docs.chocolatey.org/en-us/create/commands/api-key) - retrieves, saves or deletes an apikey for a particular source


### PIP

ENVIRONMENT MANAGEMENT AND INTROSPECTION

- [pip install](https://pip.pypa.io/en/stable/cli/pip_install/)
- [pip uninstall](https://pip.pypa.io/en/stable/cli/pip_uninstall/)
- [pip inspect](https://pip.pypa.io/en/stable/cli/pip_inspect/) Show info about your py environment
- [pip list](https://pip.pypa.io/en/stable/cli/pip_list/)
- [pip show](https://pip.pypa.io/en/stable/cli/pip_show/) Show information about one or more installed packages
- [pip freeze](https://pip.pypa.io/en/stable/cli/pip_freeze/)
- [pip check](https://pip.pypa.io/en/stable/cli/pip_check/) Verify installed packages have compatible dependencies

HANDLING DISTRIBUTION FILES

- [pip download](https://pip.pypa.io/en/stable/cli/pip_download/)
- [pip wheel](https://pip.pypa.io/en/stable/cli/pip_wheel/)
- [pip hash](https://pip.pypa.io/en/stable/cli/pip_hash/)

PACKAGE INDEX INFORMATION

- [pip search](https://pip.pypa.io/en/stable/cli/pip_search/)

MANAGING PIP ITSELF

- [pip cache](https://pip.pypa.io/en/stable/cli/pip_cache/)
- [pip config](https://pip.pypa.io/en/stable/cli/pip_config/)
- [pip debug](https://pip.pypa.io/en/stable/cli/pip_debug/)


### Scoop
```
alias          Manage scoop aliases
bucket         Manage Scoop buckets
cache          Show or clear the download cache
checkup        Check for potential problems
cleanup        Cleanup apps by removing old versions
config         Get or set configuration values
create         Create a custom app manifest
help           Show help for a command
hold           Hold an app to disable updates
home           Opens the app homepage
info           Display information about an app
install        Install apps
prefix         Returns the path to the specified app
reset          Reset an app to resolve conflicts
search         Search available apps
status         Show status and check for new app versions
unhold         Unhold an app to enable updates
uninstall      Uninstall an app
update         Update apps, or Scoop itself
virustotal     Look for app's hash on virustotal.com
which          Locate a shim/executable (similar to 'which' on Linux)

list stuff
export         Exports (an importable) list of installed apps
list           List installed apps
depends        List dependencies for an app

```


commands:
- list - list local plugins / resources
- search - search manifest repo
- install / add
  - when installing something that already is installed. say it's already installed and return true/success
  - when forcing reinstall, check if there is a default plugin. if there is, do we uninstall the default one?
- uninstall / remove

plugin commands
- enable
- disable

optional commands
- help: launch docs url
- launch / run / open / show

Support "any" app. even if not coded for it. if the app has python.
e.g. install generic qt tool, with qt dependency
- find PATH
- "pip" install module to path, or clone repo to path.

