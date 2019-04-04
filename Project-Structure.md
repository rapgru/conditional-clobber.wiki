# Directory Structure

```
.
+-- public
+-- src            <= holds webapp source
|   +-- assets            <= contains all assets of the webapp
|   +-- services            <= contains all service files
|   |   +-- <service_name>
|   |   |   +-- <service_name>.js
|   |   |   +-- additional_files.js            <= services many import other js files
|   +-- store            <= contains vuex files
|   |   +-- index.js            <= main vuex file
|   |   +-- modules            <= contains vuex modules
|   |   |   +-- <module_name>.js
|   +-- views            <= contains vue router views
|   |   +-- <view_name>
|   |   |   +-- <view_name>.vue
|   |   |   +-- components            <= contains all vue components for this view
|   |   |   |   +-- <component_name>.vue
|   +-- App.vue            <= main component of the webapp
|   +-- main.js            <= main javascript entry point of the web app
|   +-- router.js            <= setup of vue router
+-- src-cordova            <= folder where cordova builds its native apps
+-- tests
|   +-- unit
|   |   +-- services            <= contains service unit tests
|   |   |   +-- <service_name>
|   |   |   |   +-- contract.spec.js            <= tests for fullfillment of service contract
|   |   |   |   +-- *.spec.js            <= futher functionality tests for services
|   |   +-- views            <= contains component for the different views unit tests
|   |   |   +-- <view_name>
|   |   |   |   +-- <component_name>.spec.js
|   |   +-- vuex            <= contains tests for central vuex actions
+-- wiki_data
```
# Branches

Each decoupled piece of software should be developed and tested seperately. Therefore for the development of services and views must happen on different branches.

Essentially there are the following branches:
- `<service-name>` branches for services
- `<view-name>` branches for views
- `development` for merging all services and views
- `master` for a more or less stable status of the software

The development of vuex and central parts of the software like vue router happens directly on `development`. Theoretically, each view can be tested without a ready vuex setup. But to enable testing them visually in a browser by starting the complete webapp, a minimal vuex implementation must be on `development` before the `<view_name>` branches are created. Also, all view files (`<view_name>.vue`) must exist in `development` (they may be empty)

# Names

## Services

| Display Name | Name |
| - | - |
| Machine Learning Service | ml-service |
| Picture Renderer Service | picture-service |

## Views

| Display Name | Name |
| - | - |
| Settings | settings |
| Main | main |
| Travel | travel |
| Impressum | impressum |
| Introduction | intro |

## Components

Names for components can be choosed individually.