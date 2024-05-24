The package manifest defines the settings of a [[package]] and lives on the [[package repo]]

- repo_url
- description


- [ ] TODO move default action logic to a json, instead of python code.
- install_actions
  - override the default action settings, e.g.  
    the default actions for blender are `blender_requirements` and "blender_addon".  
    instead we define these manually here.
```json
  "install_actions" : [
    {
      "name": "blender_requirements",
      "kwargs": {
        "requirements": ["scipy"]
      }
    },
    "blender_addon"
  ]
```  

- actions  
 define custom extra actions.
```json
  "actions" : [
    {
      "label": "open the tool",
      "command": "import my_tool;my_tool.show()"
    },
    {
      "label": "print hello",
      "command": "print('hello')"
    }
  ]
```  




 