# Overall Software Architecture

The App is a webapp built with vue.js and compiled into native (android and iOS) apps with cordova. The main components are:

| Component | Description |
| - | - |
| Vue Router | with several views |
| Vuex | managing the app's state and persistence as well as calls to the 'backend' (services and extenal APIs)|
| Services | for intensive operations or modular/decoupled software parts |

Weather data is fetched from the *DarkSky Weather API*.

## Overview

[[https://github.com/rapgru/conditional-clobber/blob/master/wiki_data/overall_architecture.png|alt=Overall Architecture]]