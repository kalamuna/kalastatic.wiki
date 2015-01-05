To define a new collection you first need to edit metalsmith.json and add a new item to the metalsmith-collections array inside the plugins array.

<code>
    "plugins": {
      "metalsmith-collections": {
        "articles": {
          "pattern": "collections/articles/*.md",
          "sortBy": "order"
        }
      }
    }
</code>

The pattern should be the path to the folder containing your markdown files and then the files to search for. e.g. *.md will find all markdown files.