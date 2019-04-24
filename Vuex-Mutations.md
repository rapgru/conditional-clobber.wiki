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