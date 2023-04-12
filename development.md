Plugget is a package manager that can install plugins.
Plugins are stored in a package, which can live in a zip or in a git-repo.
Installing a package is an action.
You could also do other actions, e.g. installing dependencies.
A action can live in a package, which plugget can install to itself. 

### plugget
pure python logic to download packages and run an action.
since it's pure python, it works in all apps with python.
app specific logic, e.g. install a blender add-on, lives in actions.

features of plugget (see [[commands]])
- install (import is in install requirements in PIP)
- uninstall
- list
- search (find)
- enable/disable (optional?)
- export
- import 
- info / show
- upgrade
- favorite / take your preferences with you / save to cloud, e.g. github stars
- support multiple platforms. github

### plugget blender addon
a UI wrapper around plugget. no functionality lives in here, it's just a UI that hooks up all functionality from in plugget. [repo](https://github.com/hannesdelbeke/plugget-blender-addon)

### plugget qt UI
a generic UI written in qt, [repo](https://github.com/hannesdelbeke/plugget-qt-search)
PRO
- can be reused in any app. max maya substance blender Unreal ...
- minimises time spent on writting a new UI for each app
CON
- not native UI for e.g. Blender, Unreal, ...




