# order rule
## Add this classes to an item to change order rule


<table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-first-item</td>
    <td><code>order: -1000000;</code></td>
  </tr>
  <tr>
    <td>sb-last-item</td>
    <td><code>order: 1000000;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row-wrap">
    <div class="sb-last-item">I'll be the last item</div>
    <div class="sb-first-item">I'll be the first item</div>
    <div></div>
</div>
```
<br><br>
# align-self rule
## Add this classes to an item to change align-self rule


<table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-as-auto</td>
    <td><code>align-self: auto;</code></td>
  </tr>
  <tr>
    <td>sb-as-stretch</td>
    <td><code>align-self: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-as-center</td>
    <td><code>align-self: center;</code></td>
  </tr>
  <tr>
    <td>sb-as-flex-start</td>
    <td><code>align-self: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-as-flex-end</td>
    <td><code>align-self: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-as-baseline</td>
    <td><code>align-self: baseline;</code></td>
  </tr>
  <tr>
    <td>sb-as-initial</td>
    <td><code>align-self: initial;</code></td>
  </tr>
  <tr>
    <td>sb-as-inherit</td>
    <td><code>align-self: inherit;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row-wrap sb-ac-flex-end">
    <div class="sb-as-flex-start"></div>
    <div></div>
    <div></div>
</div>
```
<br><br>


# flex-basis rule
## Add these classes to change the dimension of an item
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-basis-is-100-percent<br>sb-flex-basis-is-a-hundred-percent</td>
    <td><code>flex-basis: 100%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-90-percent</td>
    <td><code>flex-basis: 90%</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-80-percent</td>
    <td><code>flex-basis: 80%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-70-percent</td>
    <td><code>flex-basis: 70%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-60-percent</td>
    <td><code>flex-basis: 60%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-50-percent<br>sb-flex-basis-a-half-percent</td>
    <td><code>flex-basis: 50%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-40-percent</td>
    <td><code>flex-basis: 40%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-one-third-percent</td>
    <td><code>flex-basis: 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-30-percent</td>
    <td><code>flex-basis: 30%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-25-percent<br>sb-flex-basis-is-a-quarter-percent</td>
    <td><code>flex-basis: 25%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-20-percent<br>sb-flex-basis-is-a-fifth-percent</td>
    <td><code>flex-basis: 20%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-a-sixth-percent</td>
    <td><code>flex-basis: 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-a-seventh-percent</td>
    <td><code>flex-basis: 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-an-eighth-percent</td>
    <td><code>flex-basis: 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-a-ninth-percent</td>
    <td><code>flex-basis: 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-is-10-percent<br>sb-flex-basis-is-a-tenth-percent</td>
    <td><code>flex-basis: 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-each-item-is-a-sixth-percent">
    <div>item<div>
    <div class="sb-flex-basis-is-a-tenth-percent">item<div>
    <div>item<div>
</div>
```
<br><br>


# flex-grow rule
## Add these classes to change the flex-grow rule of an item
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-grow-0</td>
    <td><code>flex-grow: 0;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-1</td>
    <td><code>flex-grow: 1;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-2</td>
    <td><code>flex-grow: 2;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-3</td>
    <td><code>flex-grow: 3;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-4</td>
    <td><code>flex-grow: 4;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-5</td>
    <td><code>flex-grow: 5;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-6</td>
    <td><code>flex-grow: 6;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-7</td>
    <td><code>flex-grow: 7;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-8</td>
    <td><code>flex-grow: 8;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-9</td>
    <td><code>flex-grow: 9;</code></td>
  </tr>
  <tr>
    <td>sb-flex-grow-10</td>
    <td><code>flex-grow: 10;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-each-item-is-a-sixth-percent-no-grow">
    <div>item<div>
    <div class="sb-flex-grow-6">item<div>
    <div>item<div>
</div>
```
<br><br>


# flex-shrink rule
## Add these classes to change the flex-shrink rule of an item
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-shrink-0</td>
    <td><code>flex-shrink: 0;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-1</td>
    <td><code>flex-shrink: 1;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-2</td>
    <td><code>flex-shrink: 2;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-3</td>
    <td><code>flex-shrink: 3;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-4</td>
    <td><code>flex-shrink: 4;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-5</td>
    <td><code>flex-shrink: 5;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-6</td>
    <td><code>flex-shrink: 6;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-7</td>
    <td><code>flex-shrink: 7;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-8</td>
    <td><code>flex-shrink: 8;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-9</td>
    <td><code>flex-shrink: 9;</code></td>
  </tr>
  <tr>
    <td>sb-flex-shrink-10</td>
    <td><code>flex-shrinkw: 10;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-each-item-is-a-sixth-percent">
    <div>item<div>
    <div class="sb-flex-shrink-3">item<div>
    <div>item<div>
</div>
```