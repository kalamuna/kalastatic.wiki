The Metalsmith plugin one would thing to use for icnluding content partials: https://www.npmjs.com/package/metalsmith-include
is broken, don't use it!

We can leverage collections to do this somewhat cleanly:

In your metalsmith.json, create a collection you want your contentblock to live in:
```
      "aboutPageIntroBlock": {
        "pattern": "partials/about-content-blocks/aboutPageIntroBlock.md",
      }
```

in your partial (eg. ./partials/generic-copy-block.html):
```
<div classs="copy-block generic">
 <h3 class="block-title">{{title|safe}}</h3>
 <p class="content">
   {{contents|safe}}
 </p>
</div>
```

in your template (eg ./templates/about.html):
```
  {% for key, block in collections.aboutPageIntroBlock %}
    {% include "./partials/generic-copy-block.html" with block only%}
  {% endfor %}
```

Note the "with block only" in the template, this passes only the needed variables to the template, reducing memory overhead and buildtimes, it also means that the partial should access variables directly (that is to say: {{title|safe}} instead of {{block.title|safe}}.
