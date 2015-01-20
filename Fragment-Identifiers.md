In order to use fragment identifiers in the url you need to add a slash before the fragment. e.g.

Instead of:
```
<a href="/page#thing">
```

do it like this:
```
<a href="/page/#thing">
```

This is because of the permalink plugin apparently. Thiago may be able to elaborate more.