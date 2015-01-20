Metalsmith by default makes the contents of metalsmith.json['metadata'] available to all templates in all contexts, so they are accessible as 'globals' 

Here's an example, in:
https://github.com/kalamuna/kalastatic/blob/master/templates/html.html
We include
https://github.com/kalamuna/kalastatic/blob/master/templates/partials/header-fixednav.html
by calling include: `{% include "./partials/header-fixednav.html" %}`

in header-fixednav.html we look through metadata.nav like this:
```
  {% for navitem in nav %}
    <li class="{{navitem.name|slug}}">
      <a href="{{navitem.url}}">{{navitem.name}}</a>
    </li>
  {% endfor %}
```

we don't build the URL from the slug so that we can have non-flat hiearchies… eg: `sectionName/something/`