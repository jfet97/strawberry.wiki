# Use these classes to build a flexbox container faster
<br><br>
# flex-direction rule and flex-wrap rule
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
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
    <td>sb-flex-reverse-row-nowrap</td>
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
    <td>sb-flex-reverse-column-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse nowrap;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap">
</div>
```
<br>

# wrap-reverse and flex-inline
## Add these classes to the flexbox container to change wrap direction and inline rules
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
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
<div class="sb-flex-reverse-row-nowrap sb-flex-inline">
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
<br>

# justify-content rule
## Add these classes to the flexbox container to change the justify-content rule
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-jc-flex-start</td>
    <td><code>justify-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-jc-flex-end</td>
    <td><code>justify-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-jc-center</td>
    <td><code>justify-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-jc-space-bn</td>
    <td><code>justify-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-jc-space-ad</td>
    <td><code>justify-content: space-around;</code></td>
  </tr>
  <tr>
    <td>sb-jc-initial</td>
    <td><code>justify-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-jc-inherit</td>
    <td><code>justify-content: flex-inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-jc-flex-space-ad">
    <div><div>
</div>
```
<br>

# align-items rule
## Add these classes to the flexbox container to change the align-items rule
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-ai-stretch</td>
    <td><code>align-items: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-ai-center</td>
    <td><code>align-items: center;</code></td>
  </tr>
  <tr>
    <td>sb-ai-flex-start</td>
    <td><code>align-items: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-ai-flex-end</td>
    <td><code>align-items: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-ai-baseline</td>
    <td><code>align-items: baseline;</code></td>
  </tr>
  <tr>
    <td>sb-ai-initial</td>
    <td><code>align-items: initial;</code></td>
  </tr>
  <tr>
    <td>sb-ai-inherit</td>
    <td><code>align-items: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-ai-center">
    <div><div>
</div>
```
<br>

# align-content rule
## Add these classes to the flexbox container to change the align-content rule
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-ac-stretch</td>
    <td><code>align-content: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-ac-center</td>
    <td><code>align-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-ac-flex-start</td>
    <td><code>align-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-ac-flex-end</td>
    <td><code>align-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-ac-space-bn</td>
    <td><code>align-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-ac-space-ad</td>
    <td><code>align-content: space-around</code></td>
  </tr>
  <tr>
    <td>sb-ac-initial</td>
    <td><code>align-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-ac-inherit</td>
    <td><code>align-content: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-reverse-row-nowrap sb-ac-center">
    <div><div>
</div>
```
<br>

#  flex rule
## Add these classes to change items dimension
<br><br>

### flex-grow:1 and flex-shrink:1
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
    <td>sb-each-item-is-50-percent<br>sb-each-item-a-half</td>
    <td><code>flex: 1 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent</td>
    <td><code>flex: 1 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third</td>
    <td><code>flex: 1 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent</td>
    <td><code>flex: 1 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent<br>sb-each-item-is-a-quarter</td>
    <td><code>flex: 1 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent<br>sb-each-item-is-a-fifth</td>
    <td><code>flex: 1 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth</td>
    <td><code>flex: 1 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh</td>
    <td><code>flex: 1 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-is-an-eighth</td>
    <td><code>flex: 1 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth</td>
    <td><code>flex: 1 1 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent<br>sb-each-item-is-a-tenth</td>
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

### flex-grow:0 and flex-shrink:1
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
    <td>sb-each-item-is-50-percent-no-grow<br>sb-each-item-a-half-no-grow</td>
    <td><code>flex: 0 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent-no-grow</td>
    <td><code>flex: 0 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third-no-grow</td>
    <td><code>flex: 0 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent-no-grow</td>
    <td><code>flex: 0 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent-no-grow<br>sb-each-item-is-a-quarter-no-grow</td>
    <td><code>flex: 0 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent-no-grow<br>sb-each-item-is-a-fifth-no-grow</td>
    <td><code>flex: 0 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth-no-grow</td>
    <td><code>flex: 0 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh-no-grow</td>
    <td><code>flex: 0 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-an-eighth-no-grow</td>
    <td><code>flex: 0 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth-no-grow</td>
    <td><code>flex: 0 1 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent-no-grow<br>sb-each-item-is-a-tenth-no-grow</td>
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
<br><br>

### flex-grow:1 and flex-shrink:0
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-each-item-is-100-percent-no-shrink<br>sb-each-item-is-a-hundred-percent-no-shrink</td>
    <td><code>flex: 1 0 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-90-percent-no-shrink</td>
    <td><code>flex: 1 0 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-80-percent-no-shrink</td>
    <td><code>flex: 1 0 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-70-percent-no-shrink</td>
    <td><code>flex: 1 0 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-60-percent-no-shrink</td>
    <td><code>flex: 1 0 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-percent-no-shrink<br>sb-each-item-a-half-no-shrink</td>
    <td><code>flex: 1 0 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent-no-shrink</td>
    <td><code>flex: 1 0 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third-no-shrink</td>
    <td><code>flex: 1 0 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent-no-shrink</td>
    <td><code>flex: 1 0 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent-no-shrink<br>sb-each-item-is-a-quarter-no-shrink</td>
    <td><code>flex: 1 0 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent-no-shrink<br>sb-each-item-is-a-fifth-no-shrink</td>
    <td><code>flex: 1 0 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth-no-shrink</td>
    <td><code>flex: 1 0 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh-no-shrink</td>
    <td><code>flex: 1 0 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-an-eighth-no-shrink</td>
    <td><code>flex: 1 0 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth-no-shrink</td>
    <td><code>flex: 1 0 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent-no-shrink<br>sb-each-item-is-a-tenth-no-shrink</td>
    <td><code>flex: 1 0 10%;</code></td>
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
<br><br>

### flex-grow:0 and flex-shrink:1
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
    <td>sb-each-item-is-50-percent-no-grow<br>sb-each-item-a-half-no-grow</td>
    <td><code>flex: 0 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-40-percent-no-grow</td>
    <td><code>flex: 0 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-one-third-no-grow</td>
    <td><code>flex: 0 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-30-percent-no-grow</td>
    <td><code>flex: 0 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-25-percent-no-grow<br>sb-each-item-is-a-quarter-no-grow</td>
    <td><code>flex: 0 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-20-percent-no-grow<br>sb-each-item-is-a-fifth-no-grow</td>
    <td><code>flex: 0 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-sixth-no-grow</td>
    <td><code>flex: 0 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-seventh-no-grow</td>
    <td><code>flex: 0 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-an-eighth-no-grow</td>
    <td><code>flex: 0 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-a-ninth-no-grow</td>
    <td><code>flex: 0 1 11.11%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-10-percent-no-grow<br>sb-each-item-is-a-tenth-no-grow</td>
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