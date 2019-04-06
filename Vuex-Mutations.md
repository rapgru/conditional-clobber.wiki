# Weather Mutations

The tree for all weather mutations looks like the following:
```javascript
mutations: {
  weather: {
    currently: {
      // Mutations
    },
    midday: {
      // Mutations
    },
    daily: {
      // Mutations
    },
  },
},
```

The following describes how a mutation for one of the weather states looks like:

```javascript
set<attribute>(state, <attribute>) {
  state.weather.<time>.<attribute> = <attribute>;
},
```

Note that `<attribute>` has to be swapped with the actual name of attribute and `<time>` has to be changed either with `currently`, `daily` or `midday`.