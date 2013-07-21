Before you can install a new component, you will need to create a simple config file.

In the **_build** folder create new file and name it **config.json** and open it.

# General part
Start with creating an empty JSON and add some general info about the component.
### Available properties:
* **name** (required) - Name of the component
* **lowCaseName** (required) - Name of the component in lower case
* **description** (optional, default: '') - Some piece of information about the component
* **author** (required) - Probably your name / nickname or whatever you want
* **version** (required) - Version of your component

### Example
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
}
```

# Package part
In this part we will add some elements, system settings and menus.

**Wrapper:** package
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
    ,"package":{
    }
}
```
## Actions
**Wrapper:** actions (array)
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
    ,"package":{
        "actions": []
    }
}
```
### Available properties:
* **id** (required) - Action ID, used only in config's scope
* **controller** (required) - Controller's name (index in the most of cases)
* **hasLayout** (optional, default: 1) - Include manager layout
* **langTopics** (optional, default: $lowCaseName$:default) - Lexicon's lopic
* **assets** (optional, default: '')

### Example
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
    ,"package":{
        "actions": [{
            "id": 1
            ,"controller": "index"
            ,"hasLayout": 1
            ,"langTopics": "package:default"
            ,"assets": ""
        }]
    }
}
```
## Menus
**Wrapper:** menus (array)
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
    ,"package":{
        "actions": [{
            "id": 1
            ,"controller": "index"
            ,"hasLayout": 1
            ,"langTopics": "package:default"
            ,"assets": ""
        }]
        ,"menus": []
    }
}
```
### Available properties:
* **text** (required) - Menu text
* **description** (optional, default: '') - Menu description
* **action** (required, default: 1) - Action ID from this config
* **parent** (optional, default: components) - Parent menu
* **icon** (optional, default: '')
* **menuIndex** (optional, default: 0)
* **params** (optional, default: '')
* **handler** (optional, default: '')

### Example
```json
{
    "name": "Package"
    ,"lowCaseName": "package"
    ,"description": "Package description"
    ,"author": "Author name"
    ,"version": "1.0.0"
    ,"package":{
        "actions": [{
            "id": 1
            ,"controller": "index"
            ,"hasLayout": 1
            ,"langTopics": "package:default"
            ,"assets": ""
        }]
        ,"menus": [{
            "text": "package"
            ,"description": "package.menu_desc"
            ,"action": 1
            ,"parent": "components"
            ,"icon": ""
            ,"menuIndex": 0
            ,"params": ""
            ,"handler": ""
        }]
    }
}
```