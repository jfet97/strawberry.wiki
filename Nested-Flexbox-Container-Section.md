# What about nested flexbox?
<br><br>
# flex-direction rule and flex-wrap rule
## Add these classes to the flexbox container to automagically force flexbox items to become flexbox containers as well
### It works only for \<a>, \<div>, \<li> and \<ul> items.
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


# wrap-reverse and flex-inline
## Add these classes to the flexbox container to change wrap direction and inline rules for nested flexbox containers
### It works only for \<a>, \<div>, \<li> and \<ul> items.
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
<br>

# justify-content rule
## Add these classes to the flexbox container to change the justify-content rule for nested flexbox containers
### It works only for \<a>, \<div>, \<li> and \<ul> items.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-nested-jc-flex-start</td>
    <td><code>justify-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-flex-end</td>
    <td><code>justify-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-center</td>
    <td><code>justify-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-space-bn</td>
    <td><code>justify-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-space-ad</td>
    <td><code>justify-content: space-around;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-initial</td>
    <td><code>justify-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-nested-jc-inherit</td>
    <td><code>justify-content: flex-inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-nested-flex-row-nowrap sb-nested-jc-space-ad">
    <div><div>
</div>
```
<br>

# align-items rule
## Add these classes to the flexbox container to change the align-items rule for nested flexbox containers
### It works only for \<a>, \<div>, \<li> and \<ul> items.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-nested-ai-stretch</td>
    <td><code>align-items: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-center</td>
    <td><code>align-items: center;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-flex-start</td>
    <td><code>align-items: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-flex-end</td>
    <td><code>align-items: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-baseline</td>
    <td><code>align-items: baseline;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-initial</td>
    <td><code>align-items: initial;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ai-inherit</td>
    <td><code>align-items: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-nested-flex-row-nowrap sb-nested-ai-center">
    <div><div>
</div>
```
<br>

# align-content rule
## Add these classes to the flexbox container to change the align-content rule for nested flexbox containers
### It works only for \<a>, \<div>, \<li> and \<ul> items.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-nested-ac-stretch</td>
    <td><code>align-content: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-center</td>
    <td><code>align-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-flex-start</td>
    <td><code>align-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-flex-end</td>
    <td><code>align-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-space-bn</td>
    <td><code>align-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-space-ad</td>
    <td><code>align-content: space-around</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-initial</td>
    <td><code>align-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-nested-ac-inherit</td>
    <td><code>align-content: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-nested-flex-row-nowrap sb-nested-ac-space-bn">
    <div><div>
</div>
```
<br>

# Add these classes to change items dimension
## flex-grow:1 and flex-shrink:1
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-each-item-is-100-percent<br>sb-each-item-is-a-hundred-percent</td>
    <td><code>flex: 1 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-90-percent</td>
    <td><code>flex: 1 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-80-percent</td>
    <td><code>flex: 1 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-70-percent</td>
    <td><code>flex: 1 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-60-percent</td>
    <td><code>flex: 1 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-percent<br>sb-each-item-a-half-percent</td>
    <td><code>flex: 1 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent</td>
    <td><code>flex: 1 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third-percent</td>
    <td><code>flex: 1 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent</td>
    <td><code>flex: 1 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent<br>sb-each-item-is-a-quarter-percent</td>
    <td><code>flex: 1 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent<br>sb-each-item-is-a-fifth-percent</td>
    <td><code>flex: 1 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth-percent</td>
    <td><code>flex: 1 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh-percent</td>
    <td><code>flex: 1 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-is-an-eighth-percent</td>
    <td><code>flex: 1 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth-percent</td>
    <td><code>flex: 1 1 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent<br>sb-each-item-is-a-tenth-percent</td>
    <td><code>flex: 1 1 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-each-item-is-a-sixth-percent">
    <div>item<div>
    <div>item<div>
    <div>item<div>
</div>
```
<br><br>
## flex-grow:0 and flex-shrink:1
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-each-item-is-100-percent-no-grow<br>sb-each-item-is-a-hundred-percent-no-grow</td>
    <td><code>flex: 0 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-90-percent-no-grow</td>
    <td><code>flex: 0 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-80-percent-no-grow</td>
    <td><code>flex: 0 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-70-percent-no-grow</td>
    <td><code>flex: 0 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-60-percent-no-grow</td>
    <td><code>flex: 0 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-percent-no-grow<br>sb-each-item-a-half-percent-no-grow</td>
    <td><code>flex: 0 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent-no-grow</td>
    <td><code>flex: 0 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third-percent-no-grow</td>
    <td><code>flex: 0 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent-no-grow</td>
    <td><code>flex: 0 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent-no-grow<br>sb-each-item-is-a-quarter-percent-no-grow</td>
    <td><code>flex: 0 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent-no-grow<br>sb-each-item-is-a-fifth-percent-no-grow</td>
    <td><code>flex: 0 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth-percent-no-grow</td>
    <td><code>flex: 0 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh-percent-no-grow</td>
    <td><code>flex: 0 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-is-an-eighth-percent-no-grow</td>
    <td><code>flex: 0 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth-percent-no-grow</td>
    <td><code>flex: 0 1 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent-no-grow<br>sb-each-item-is-a-tenth-percent-no-grow</td>
    <td><code>flex: 0 1 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-each-item-is-a-sixth-percent-no-grow">
    <div>item<div>
    <div>item<div>
    <div>item<div>
</div>
```