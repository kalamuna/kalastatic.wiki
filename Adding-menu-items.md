In order to add new menu items you need to add a new item to the 'nav' array in metalsmith.json. Each array is an object containing 'name', 'title', and 'url' for the menu item. 

```    
"nav": [
      {
        "name": "About",
        "title": "About Us",
        "url": "/about"
      },
    ]
```