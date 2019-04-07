# General

The conditional clobber Vuex mutations use the [`vuex-nested-mutations`](https://github.com/jdcrecur/vuex-nested-mutations) 'enhancer', to provide a logical structure of mutations.

When given a object like the following:

```javascript
{
  a: {
    b(state, arg) {
      /* my mutation */
    }
  }
}
```

It makes this mutation callable with `store.commit('a.b', arg)`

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