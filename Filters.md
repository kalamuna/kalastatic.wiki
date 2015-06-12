Swig documentation for filters is here: http://paularmstrong.github.io/swig/docs/filters/

## Limit
We have built a custom filter that is able to limit output to a certain length. This is useful for teasers and the like.

It can be used in the following ways: 
```
    // Defaults to 140 characters because Twitter.
    <p>{{contents|limit)}}</p>
```

```
    // Limit to a specific number of characters.
    <p>{{contents|limit(200)}}</p>
```

```
    // Usable with other filters.
    <p>{{contents|safe|limit(100)}}</p>
```


Note that you will probably want to use the `limit` filter in combination with the `safe` filter in order that markup gets rendered instead of printed out.