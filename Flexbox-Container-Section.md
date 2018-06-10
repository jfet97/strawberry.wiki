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
    <td>sb-flex-rev-row-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-rev-row-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: row-reverse nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-col-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-col-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column nowrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-rev-col-wrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse wrap;</code></td>
  </tr>
  <tr>
    <td>sb-flex-rev-col-nowrap</td>
    <td><code>display: flex;</code><br><code>flex-flow: column-reverse nowrap;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap">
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
    <td>sb-flex-rev-wrap</td>
    <td><code>flex-wrap: wrap-reverse;</code></td>
  </tr>
</table>

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap sb-flex-inline">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-wrap sb-flex-rev-wrap">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-wrap sb-flex-inline sb-flex-rev-wrap">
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
<div class="sb-flex-rev-row-nowrap sb-jc-space-ad">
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
<div class="sb-flex-rev-row-nowrap sb-ai-center">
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
<div class="sb-flex-rev-row-nowrap sb-ac-center">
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
    <td>sb-each-item-100</td>
    <td><code>flex: 1 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-90</td>
    <td><code>flex: 1 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-80</td>
    <td><code>flex: 1 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-70</td>
    <td><code>flex: 1 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-60</td>
    <td><code>flex: 1 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50</td>
    <td><code>flex: 1 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-40</td>
    <td><code>flex: 1 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-third</td>
    <td><code>flex: 1 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-30</td>
    <td><code>flex: 1 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-quarter</td>
    <td><code>flex: 1 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-20</td>
    <td><code>flex: 1 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-sixth</td>
    <td><code>flex: 1 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-seventh</td>
    <td><code>flex: 1 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-eighth</td>
    <td><code>flex: 1 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-ninth</td>
    <td><code>flex: 1 1 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-10</td>
    <td><code>flex: 1 1 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap sb-each-item-sixth">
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
    <td>sb-each-item-100-nog</td>
    <td><code>flex: 0 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-90-nog</td>
    <td><code>flex: 0 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-80-nog</td>
    <td><code>flex: 0 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-70-nog</td>
    <td><code>flex: 0 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-60-nog</td>
    <td><code>flex: 0 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-nog</td>
    <td><code>flex: 0 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-40-nog</td>
    <td><code>flex: 0 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-third-nog</td>
    <td><code>flex: 0 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-30-nog</td>
    <td><code>flex: 0 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-quarter-nog</td>
    <td><code>flex: 0 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-20-nog</td>
    <td><code>flex: 0 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-sixth-nog</td>
    <td><code>flex: 0 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-seventh-nog</td>
    <td><code>flex: 0 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-eighth-nog</td>
    <td><code>flex: 0 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-ninth-nog</td>
    <td><code>flex: 0 1 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-10-nog</td>
    <td><code>flex: 0 1 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap sb-each-item-sixth-nog">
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
    <td>sb-each-item-100-nos</td>
    <td><code>flex: 1 0 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-90-nos</td>
    <td><code>flex: 1 0 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-80-nos</td>
    <td><code>flex: 1 0 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-70-nos</td>
    <td><code>flex: 1 0 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-60-nos</td>
    <td><code>flex: 1 0 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-nos</td>
    <td><code>flex: 1 0 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-40-nos</td>
    <td><code>flex: 1 0 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-third-nos</td>
    <td><code>flex: 1 0 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-30-nos</td>
    <td><code>flex: 1 0 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-quarter-nos</td>
    <td><code>flex: 1 0 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-20-nos</td>
    <td><code>flex: 1 0 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-sixth-nos</td>
    <td><code>flex: 1 0 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-seventh-nos</td>
    <td><code>flex: 1 0 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-eighth-nos</td>
    <td><code>flex: 1 0 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-ninth-nos</td>
    <td><code>flex: 1 0 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-10-nos</td>
    <td><code>flex: 1 0 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap sb-each-item-20-nos">
    <div>item<div>
    <div>item<div>
    <div>item<div>
</div>
```
<br><br>

### flex-grow:0 and flex-shrink:0
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-each-item-100-nogs</td>
    <td><code>flex: 0 0 100%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-90-nogs</td>
    <td><code>flex: 0 0 90%</code></td>
  </tr>
  <tr>
    <td>sb-each-item-80-nogs</td>
    <td><code>flex: 0 0 80%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-70-nogs</td>
    <td><code>flex: 0 0 70%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-60-nogs</td>
    <td><code>flex: 0 0 60%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-is-50-nogs</td>
    <td><code>flex: 0 0 50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-40-nogs</td>
    <td><code>flex: 0 0 40%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-third-nogs</td>
    <td><code>flex: 0 0 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-30-nogs</td>
    <td><code>flex: 0 0 30%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-quarter-nogs</td>
    <td><code>flex: 0 0 25%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-20-nogs</td>
    <td><code>flex: 0 0 20%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-sixth-nogs</td>
    <td><code>flex: 0 0 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-seventh-nogs</td>
    <td><code>flex: 0 0 14.2857%;</code></td>
  </tr>
  <tr>
    <td>ssb-each-item-eighth-nogs</td>
    <td><code>flex: 0 0 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-ninth-nogs</td>
    <td><code>flex: 0 0 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-each-item-10-nogs</td>
    <td><code>flex: 0 0 10%;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row-nowrap sb-each-item-sixth-nogs">
    <div>item<div>
    <div>item<div>
    <div>item<div>
</div>
```