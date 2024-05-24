- repo_url
- description


- [ ] TODO move default action logic to a json, instead of python code.
- actions
  - override the default action settings, e.g.  
    the default actions for blender are `blender_requirements` and "blender_addon".  
    instead we define these manually here.
```json
  "actions" : [
    {
      "name": "blender_requirements",
      "kwargs": {
        "requirements": ["scipy"]
      }
    },
    "blender_addon"
  ]
```  

- [ ] TODO implement  
we can also define extra actions.
```json
  "actions" : [
    "blender_requirements",
    "blender_addon",
    {
      "name": "run_py_command",
      "label": "open the tool",
      "kwargs": {
        "command": "import my_tool;my_tool.show()"
      }
    },
    {
      "name": "run_py_command",
      "label": "print hello",
      "kwargs": {
        "command": "print('hello')"
      }
    }
  ]
```  




 