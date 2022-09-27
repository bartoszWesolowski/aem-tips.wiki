# HTL
* separates logic from presentation
* simple to write and understand

# Documentation
* [Getting started with HTL](https://docs.adobe.com/content/help/en/experience-manager-htl/using/getting-started/getting-started.html)
* [Full Specyfication](https://github.com/adobe/htl-spec/blob/master/SPECIFICATION.md)

# Examples
## [data-sly-text](https://github.com/adobe/htl-spec/blob/master/SPECIFICATION.md#222-text)
* Sets the content of current element - element content is replaced with given value.
* Value required
* Basic example
```
============ Markup ============
<p data-sly-text="Hello world">This text would never be shown.</p>

============ Output ============
<p>Hello world</p>
```

* Whole content is replaced with given text
```
============ Markup ============
<div data-sly-text="Text provided in data-sly-text">
    <p>some text in p element</p>
    <div>some other element</div>
</div>

============ Output ============
<div>
    Text provided in data-sly-text
</div>
```

* If value is empty it will display given tag with no content
```html
============ Markup ============
<div data-sly-text="${null}">
  <p>data-sly-text with null value</p>
  <div>this will not be rendered</div>
</div>

============ Output ============
<div></div>
```
* Other examples from documentation
```html
<p data-sly-text="${''}"></p>    <!--/* outputs: */--> <p></p>
<p data-sly-text="${[]}"></p>    <!--/* outputs: */--> <p></p>
<p data-sly-text="${0}"></p>     <!--/* outputs: */--> <p>0</p>
<p data-sly-text="${false}"></p> <!--/* outputs: */--> <p>false</p>
```

* By default context is set to **text** but it can be changed
```html
============ Markup ============
<p data-sly-text="${'<strong>Bold and Proud</strong>' @ context='html'}"></p>

============ Output ============
<strong>Bold and Proud</strong>
```
Without context change the default one is used and text is escaped:
```html
============ Markup ============
<p data-sly-text="${'<strong>Bold and Proud</strong>'}"></p>

============ Output ============
&lt;strong&gt;Bold and Proud&lt;/strong&gt;
```