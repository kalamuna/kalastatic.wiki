In your metalsmith.json

Create your collection (we like to let the folder structure do the filtering)
```
    "metalsmith-collections": {
      "articles": {
        "pattern": "collections/articles/*.md",
        "sortBy": "order"
      }
    }
```

Set up your md files:
```
---
title: A Title Here
permalink: false
order: 1
---

Lorem ipsum here... 
```

(if we rely on using {{title|slug}} we can avoid extra slug keys in our frontmatter... )

and in our template html
```
    <section class="cool-things">
      <div class="teasers">
      {% for article in collections.articles %}
        {% include "./partials/teaser.html" with article only %}
      {% endfor %}
      </div>
    </section>
```

The partial ./partials/teaser.html
```
<article class="teaser">
  <div class="wrapper">
    <div class="photo">
      <img data-src="holder.js/200x100/#222:#aaa/text:{{article.title|slug}}">
    </div>
    <h3>{{title}}</h3>
    <p>{{contents|safe}}</p>
  </div>
</article>
```
Note the use of "with article only" which passes just that object to the template (reducing memory overhead) it also allows one to access subkeys directly (so {{title}} not {{article.title}}) in the partial:

