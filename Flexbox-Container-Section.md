# Flexbox container
## Use these classes to build a flexbox container faster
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
