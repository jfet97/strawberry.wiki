# Welcome to the strawberry wiki!

Strawberry is a CSS non-framework based on flexbox to help designers and developers in their work.  
<br><br>
# Documentation
Read me!
<br><br>


## Flexbox container
### Use these classes to build a flexbox container faster
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-row-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-row-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-reverse-row-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-reverse-row-no-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-column-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-column-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-reverse-column-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-reverse-column-no-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse nowrap;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-no-wrap">
</div>
```
<br>

### Add these classes to the flexbox container to change wrap direction and inline rules
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-inline</td>
    <td><code>display: inline-flex;</code></td>
  </tr>
  <tr>
    <td>sb-flex-reverse-wrap</td>
    <td><code>flex-wrap: wrap-reverse;</code></td>
  </tr>
</table>

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-no-wrap sb-flex-inline">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-wrap sb-flex-reverse-wrap">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-wrap sb-flex-inline sb-flex-reverse-wrap">
</div>
```

<br><br>
## What about nested flexbox?


### Add these classes to the flexbox container to automagically force flexbox items to become flexbox containers as well
P.S. It works only for <a>, <div>, <li> and <ul> items.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning for all items</th></tr>
  </thead>
  <tr>
    <td>sb-nested-flex-row-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row wrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-row-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-reverse-row-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-reverse-row-no-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-column-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column wrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-column-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-reverse-column-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-reverse-column-no-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse nowrap;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-wrap sb-nested-flex-column-nowrap">
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
</div>
```
<br>

### Add these classes to the flexbox container to change wrap direction and inline rules for nested flexbox 
<table>
  <thead>
        <tr><th>Class</th><th>Meaning for all items</th></tr>
  </thead>
  <tr>
    <td>sb-nested-flex-inline</td>
    <td><code>display: inline-flex;</code></td>
  </tr>
  <tr>
    <td>sb-nested-flex-reverse-wrap</td>
    <td><code>flex-wrap: wrap-reverse;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-wrap sb-nested-flex-column-wrap sb-nested-flex-reverse-wrap"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```
<br>


**What if you need a nested flexbox container different from others?** <br>You can override general nested flexbox rules simply adding one of the main flexbox container classes to it.


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-wrap sb-nested-flex-column-wrap sb-nested-flex-reverse-wrap"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div class="sb-flex-row-nowrap"><span>This div is a flexbox item and a flexbox container as well, with his own rules</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```