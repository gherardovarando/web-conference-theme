## web-conference-theme for Jekyll based website

This simple Jekyll theme can be used to build conference pages..  

See the [live demo](https://gherardovarando.github.io/web-conference-theme/).


### Quick start

1. Add `web-conference-theme` as a [remote theme](https://github.blog/2017-11-29-use-any-theme-with-github-pages/) in the `_config` file of your Jekyll's site 
 
```
remote_theme: gherardovarando/web-conference-theme
```


### Usage


#### CSS classes

You can use the following classes in the deadlines and places, you can also use it in HTML or Markdown directly (e.g. `{: .important}`) 

- **important** `#f2dede` (bg), `#a94442` (text)
- **warning** `#fcf8e3` (bg), `#8a6d3b` (text)
- **success** `#dff0d8` (bg), `#3c763d` (text)
- **optional** `#f5f5f5` (bg), `#777777` (text)
- **information** `#e8f0fe` (bg), `#1967d2` (text)

#### Tables on small screens

Add the class `stack-small` to a table and `data-label="..."` to each cell: on screens narrower
than 800px every row becomes a card, with each cell under its label. The header row
(`tr class="title"`) is hidden there. `_includes/talks.html` uses it.

```
<table class="stack-small">
  <tr class="title"><th>Date</th><th>Speaker</th></tr>
  <tr><td data-label="Date">9 January</td><td data-label="Speaker">A. Name</td></tr>
</table>
```

#### Home 

Use `layout: front` for the landing page (`index.md` or `index.html`). 

#### Committee


#### Important Dates


#### News


#### Locations and map  
