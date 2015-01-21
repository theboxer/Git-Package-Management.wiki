Before you can install a new component, you will need to create a simple config file.

In the **_build** folder create new file and name it **config.json** and open it.

All sections except the general are optional.

If a section is not needed/used, remove it from the config.json.

# General part
Start with creating an empty JSON and add some general info about the component.
#### Available properties:
* **name** (required) - Name of the component
* **lowCaseName** (required) - Name of the component in lower case
* **description** (optional, default: '') - Some piece of information about the component
* **author** (required) - Probably your name / nickname or whatever you want
* **version** (required) - Version of your component

#### Example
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
    "package":{}
}
```
## Actions
**Wrapper:** actions (array)

```json
{
    "package":{
        "actions": []
    }
}
```
#### Available properties:
* **id** (required) - Action ID, used only in config's scope
* **controller** (required) - Controller's name (index in the most of cases)
* **hasLayout** (optional, default: 1) - Include manager layout
* **langTopics** (optional, default: $lowCaseName$:default) - Lexicon's lopic
* **assets** (optional, default: '')

#### Example
```json
{
    "package":{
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
    "package":{
        "menus": []
    }
}
```
#### Available properties:
* **text** (required) - Menu text
* **description** (optional, default: '') - Menu description
* **action** (required, default: 1) - Action ID from this config / Action name (can be used in MODX 2.3+)
* **parent** (optional, default: components) - Parent menu
* **icon** (optional, default: '')
* **menuIndex** (optional, default: 0)
* **params** (optional, default: '')
* **handler** (optional, default: '')

#### Example
```json
{
    "package":{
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

## Elements
In this section we create some elements. During the installation, all elements are created as static.
**Wrapper:** elements
```json
{
    "package":{
        "elements": {}
    }
}
```

### Chunks

**Wrapper:** chunks (array)
```json
{
    "package":{
        "elements": {
            "chunks": []
        }
    }
}
```

#### Available properties:
* **name** (required) - Chunk's name
* **file** (optional, default: strtolower($name$).chunk.tpl) - Chunk's filename with extension
* **properties** (optional) - An array of objects, where each object has those properties:
 * **name** (required) - Name of the property
 * **description** (optional) - Description of the property
 * **type** (optional, default: textfield) - Type of property
 * **options** (optional) - Property options
 * **value** (optional) - Property default value
 * **lexicon** (optional, default:strtolower($lowCaseName$):properties) - Lexicon topic for description
 * **area** (optional) - Area of the property

#### Example
```json
{
    "package":{
        "elements": {
            "chunks": [{
                "name": "PackageChunk"
                ,"file": "packagechunk.chunk.tpl"
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "testvalue"
                }]
            }]
        }
    }
}
```

### Snippets

**Wrapper:** snippets (array)
```json
{
    "package":{
        "elements": {
            "snippets": []
        }
    }
}
```

#### Available properties:
* **name** (required) - Snippet's name
* **file** (optional, default: strtolower($name$).snippet.php) - Snippet's filename with extension
* **properties** (optional) - An array of objects, where each object has those properties:
 * **name** (required) - Name of the property
 * **description** (optional) - Description of the property
 * **type** (optional, default: textfield) - Type of property
 * **options** (optional) - Property options
 * **value** (optional) - Property default value
 * **lexicon** (optional, default:strtolower($lowCaseName$):properties) - Lexicon topic for description
 * **area** (optional) - Area of the property

#### Example
```json
{
    "package":{
        "elements": {
            "snippets": [{
                "name": "PackageSnippet"
                ,"file": "packagesnippet.snippet.php"
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "testvalue"
                }]
            }]
        }
    }
}
```

### Templates

**Wrapper:** templates (array)
```json
{
    "package":{
        "elements": {
            "templates": []
        }
    }
}
```

#### Available properties:
* **name** (required) - Template's name
* **file** (optional, default: strtolower($name$).template.tpl) - Template's filename with extension
* **properties** (optional) - An array of objects, where each object has those properties:
 * **name** (required) - Name of the property
 * **description** (optional) - Description of the property
 * **type** (optional, default: textfield) - Type of property
 * **options** (optional) - Property options
 * **value** (optional) - Property default value
 * **lexicon** (optional, default:strtolower($lowCaseName$):properties) - Lexicon topic for description
 * **area** (optional) - Area of the property

#### Example
```json
{
    "package":{
        "elements": {
            "templates": [{
                "name": "PackageTemplate"
                ,"file": "packagetemplate.template.tpl"
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "testvalue"
                }]
            }]
        }
    }
}
```

### Plugins

**Wrapper:** plugins (array)
```json
{
    "package":{
        "elements": {
            "plugins": []
        }
    }
}
```

#### Available properties:
* **name** (required) - Plugin's name
* **file** (optional, default: strtolower($name$).plugin.php) - Plugin's filename with extension
* **events** (required) - Array of events
* **properties** (optional) - An array of objects, where each object has those properties:
 * **name** (required) - Name of the property
 * **description** (optional) - Description of the property
 * **type** (optional, default: textfield) - Type of property
 * **options** (optional) - Property options
 * **value** (optional) - Property default value
 * **lexicon** (optional, default:strtolower($lowCaseName$):properties) - Lexicon topic for description
 * **area** (optional) - Area of the property

#### Example
```json
{
    "package":{
        "elements": {
            "plugins": [{
                "name": "PackagePlugin"
                ,"file": "packageplugin.plugin.php"
                ,"events": ["OnPageNotFound"]
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "testvalue"
                }]
            }]
        }
    }
}
```

### Template Variables

**Wrapper:** tvs (array)
```json
{
    "package":{
        "elements": {
            "tvs": []
        }
    }
}
```

#### Available properties:
* **caption** (required) - TV's caption
* **name** (optional, default: strtolower($caption$)) - TV's name
* **type** (optional, default: text) - TV's type
* **description** (optional, default: null) - TV's description
* **templates** (required) - Array of template names for which will be this TV allowed
* **properties** (optional) - An array of objects, where each object has those properties:
 * **name** (required) - Name of the property
 * **description** (optional) - Description of the property
 * **type** (optional, default: textfield) - Type of property
 * **options** (optional) - Property options
 * **value** (optional) - Property default value
 * **lexicon** (optional, default:strtolower($lowCaseName$):properties) - Lexicon topic for description
 * **area** (optional) - Area of the property

#### Example
```json
{
    "package":{
        "elements": {
            "tvs": [{
                "caption": "MyTV"
                ,"name": "mytv"
                ,"type": "text"
                ,"description": "This is the best TV"
                ,"templates": ["PackageTemplate"]
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "testvalue"
                }]
            }]
        }
    }
}
```

## Resources
Here you can specify Resources that should be created. Note that this is only one way process, so all changes to those Resources from MODX Manager will be lost during package update process.

**Wrapper:** resources (array)

```json
{
    "package":{
        "resources": []
    }
}
```
#### Available properties:
* **pagetitle** (required) - Page title
* **longtitle** (optional) - Long title
* **description** (optional) - Description
* **introtext** (optional) - Intro text
* **alias** (optional) - Alias
* **parent** (optional) - ID or Pagetitle of Resource that will be used as parent. Default: 0
* **content** (optional) - Content of the Resource
* **file** (optional) - path to the file that will be used as a content field
* **suffix** (optional) - Suffix that will append to the alias, which will create filename that will be check if exists and used as content. Default: .html
* **context_key** (optional) - Context that will be used for Resource. Default: web
* **template** (optional) - Template name or 0
* **class_key** (optional) - Class key of Resource. Default: modDocument
* **content_type** (optional) - Name of the content type that will be used for Resource
* **published** (optional) - 1/0 to set Resource published or not
* **isfolder** (optional) - 1/0 to set Resource as folder
* **richtext** (optional) - 1/0 to allow RichText editor
* **menuindex** (optional) - Resoruce's menu index
* **searchable** (optional) - 1/0 to set Resource searchable
* **cacheable** (optional) - 1/0 to set Resource cacheable
* **deleted** (optional) - 1/0 to set Resource as deleted. Default: 0
* **menutitle** (optional) - Menu title. Default:
* **hidemenu** (optional) - 1/0 to show Resource in menu
* **hide_children_in_tree** (optional) - 1/0 to show Resource's children in tree. Default: 0
* **show_in_tree** (optional) - 1/0 to show Resource in tree. Default: 1
* **tvs** (optional) - Array of name & value pair, where name is TV's name and value is desired value. Also can be used file option, to provide value from file.
* **others** (optional) - Array of name & value pair that will be sent to Resource's create & update processor
* **setAsHome** (optional) - 1/0 to link this Resource with Resource that is set as site_start

#### Example
```json
{
    "package":{
        "resources": [{
            "pagetitle": "Test Resources"
            ,"alias": "test-resources"
            ,"content": "Test content"
            ,"tvs": [{
                "name": "test-tv",
                "value": "Value for test TV"
            }]
        }]
    }
}
```

## System settings
Here you can specify all system settings that you need for your component. Note that all settings are automaticaly prefixed with lowCaseName (from General part) and settings core_path, assets_path and assets_url are created automatically.

**Wrapper:** systemSettings (array)

```json
{
    "package":{
        "systemSettings": []
    }
}
```
#### Available properties:
* **key** (required) - Setting's key
* **namespace** (optional, default: lowCaseName) - Setting's namespace (will be used only as a prefix for the key)
* **type** (optional, default: textfield) - Setting's type, like textfield, textarea, combo-boolean, etc.
* **area** (optional, default: default) - Setting's area
* **value** (required) - Setting's value

#### Example
```json
{
    "package":{
        "systemSettings": [{
            "key": "test_key"
            ,"type": "textfield"
            ,"area": "default"
            ,"value": "it works"
        }]
    }
}
```

# Database part
Define table's prefix and tables here

**Wrapper:** database
```json
{
    "database":{}
}
```

#### Available properties:
* **prefix** (optional, default: modx_) - Prefix for tables
* **tables** (required) - Array of object class names
* **simpleObjects** (optional) - Array of simple objects that should be loaded

#### Example
```json
{
    "database":{
        "tables": ["PackageItem"]
        ,"prefix": "modx_"
        ,"simpleObjects": ["SimplePackageItem"]
    }
}
```

# Extension package part
Define extension package here. If you don't need to specify **serviceName** and **serviceClass**, but you need to register extension package, leave the **extensionPackage** object empty.

**Wrapper:** extensionPackage
```json
{
    "extensionPackage":{}
}
```

#### Available properties:
* **serviceName** (required both, or optional both) - Service's name
* **serviceClass** (required both, or optional both) - Service's class

#### Example
```json
{
    "extensionPackage":{
        "serviceName": "package"
        ,"serviceClass": "Package"
    }
}
```

# Build part
Define build options here.

**Wrapper:** build
```json
{
    "build":{}
}
```

#### Available properties:
* **resolver** (optional) - Resolver options
* **readMe** (optional, default: docs/readme.txt) - Path to readme file
* **license** (optional, default: docs/license.txt) - Path to license file
* **changeLog** (optional, default: docs/changelog.txt) - Path to change log file
* **setupOptions** (optional) - Setup options object

#### Example
```json
{
    "build":{
        "readme": "docs/readme.txt"        
    }
}
```

## Resolver part
Define resolver options here

**Wrapper:** resolver
```json
{
    "resolver":{}
}
```

#### Available properties:
* **resolversDir** (optional, default: resolvers) - Directory for custom resolvers
* **before** (optional, default: empty array) - Array with paths to resolvers, which will be executed before assets & core file resolvers
* **after** (optional, default: empty array) - Array with paths to resolvers, which will be executed after assets & core file resolvers

#### Example
```json
{
    "resolver":{
        "resolverDir": "resolver",
        "after": ["resolve.customresolver.php"],        
    }
}
```

## Setup options part
Define setup options here

**Wrapper:** resolver
```json
{
    "setupOptions":{}
}
```

#### Available properties:
* **source** (required if setup options are used) - Script that will handle setup options, must be placed in _build folder

#### Example
```json
{
    "setupOptions":{
        "source": "setup.options.php",
    }
}
```

# Full config example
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
        ,"elements": {
            "plugins": [{
                "name": "PackagePlugin"
                ,"file": "packageplugin.plugin.php"
                ,"events": ["OnPageNotFound"]
            }]
            ,"snippets": [{
                "name": "PackageSnippet"
                ,"file": "packagesnippet.snippet.php"
                ,"properties": [{
                    "name": "testproperty"
                    ,"desc": "package.packagesnippet.testproperty"
                    ,"type": "textfield"
                    ,"options": ""
                    ,"value": "test value"
                    ,"lexicon": "package:properties"    
                    ,"area": ""
                }]
            }]
            ,"chunks": [{
                "name": "PackageChunk"
                ,"file": "packagechunk.chunk.tpl"
            }]
            ,"templates": [{
                "name": "PackageTemplate"
                ,"file": "packagetemplate.template.tpl"
            }]
            ,"tvs": [{
                "caption": "MyTV"
                ,"name": "mytv"
                ,"type": "text"
                ,"description": "This is the best TV"
                ,"templates": ["PackageTemplate"]
            }]
        }
        ,"resources": [{
            "pagetitle": "Test Resources"
            ,"alias": "test-resources"
            ,"content": "Test content"
            ,"parent": "Some Resource"
            ,"tvs": [{
                "name": "test-tv",
                "value": "Value for test TV"
            }]
            ,"others": [{
                "name": "tagger-1",
                "value": "Tag #1, Tag #2"
            }]
        }]
        ,"systemSettings": [{
            "key": "test_key"
            ,"type": "textfield"
            ,"area": "default"
            ,"value": "it works"
        }]
    }
    ,"database": {
        "tables": ["PackageItem"]
        ,"prefix": "modx_"
        ,"simpleObjects": ["SimplePackageItem"]
    }
    ,"extensionPackage": {
        "serviceName": "package"
        ,"serviceClass": "Package"
    }
    ,"build": {
        "readme": "docs/readme.txt"
        ,"resolver": {
            "resolversDir": "resolvers"
            ,"after": "resolver.customresolver.php"
        }
    }
}
```

# Minimal config example
This config shows only required params for each section. If you don't need any section, remove it.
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
        }]
        ,"menus": [{
            "text": "package"
            ,"action": 1
        }]
        ,"elements": {
            "plugins": [{
                "name": "PackagePlugin"
                ,"events": ["OnPageNotFound"]
            }]
            ,"snippets": [{
                "name": "PackageSnippet"
                ,"properties": [{
                    "name": "testproperty"
                    ,"value": "test value"
                }]
            }]
            ,"chunks": [{
                "name": "PackageChunk"
            }]
            ,"templates": [{
                "name": "PackageTemplate"
            }]
            ,"tvs": [{
                 "caption": "MyTV"
                 ,"templates": ["PackageTemplate"]
             }]
        }
        ,"resources": [{
            "pagetitle": "Test Resources"
            ,"alias": "test-resources"
            ,"content": "Test content"
            ,"tvs": [{
                "name": "test-tv",
                "value": "Value for test TV"
            }]
        }]
        ,"systemSettings": [{
            "key": "test_key"
            ,"value": "it works"
        }]
    }
    ,"database": {
        "tables": ["PackageItem"]
    }
    ,"extensionPackage": {}
    ,"build": {
        "resolver": {
            "after": "resolver.customresolver.php"
        }
    }
}
```