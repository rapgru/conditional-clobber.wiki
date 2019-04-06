# Weather Mutations

The following describes how a mutations for one of the weather states looks like:

```javascript
mutations: {
  set<attribute>(state, <attribute>) {
    state.weather.<time>.<attribute> = <attribute>;
  },
},
```

Note that `<attribute>` has to be swapped with the actual name of attribute and `<time>` has to be changed either with `currently`, `daily` or `midday`.