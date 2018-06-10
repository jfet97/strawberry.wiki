# MISC Utilities
### Some useful utilities to speed up your work!
<br><br>
## Horizontal and Vertical Alignment Utility
### It works only for \<a>, \<div>, \<li> and \<ul> elements.
<table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-all-is-centered</td>
    <td><code>justify-content: center;</code><br><code>align-items: center;</code><br><code>align-content: center;</code></td>
  </tr>
</table>
   
    
**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row-wrap sb-all-is-centered">
    <div>I'am centered horizontally and vertically</div>
</div>
```
<br><br>
## Horizontal and Vertical Alignment Utility for nested flexbox containers 
### Add this class to the main flexbox container
### It works only for \<a>, \<div>, \<li> and \<ul> items.
<table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-nested-all-is-centered</td>
    <td><code>justify-content: center;</code><br><code>align-items: center;</code><br><code>align-content: center;</code></td>
  </tr>
</table>
   
    
**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row-wrap sb-nested-flex-reverse-column-wrap sb-nested-all-is-centered">
    <!-- We are flexbox containers too -->
    <div>
        <h1>I'am centered horizontally and vertically in my flex container</h1>
        <p>I'am centered horizontally and vertically in my flex container</p>
    </div>
    <div>
        <h1>I'am centered horizontally and vertically in my flex container</h1>
        <p>I'am centered horizontally and vertically in my flex container</p>
    </div>
    <div>
        <h1>I'am centered horizontally and vertically in my flex container</h1>
        <p>I'am centered horizontally and vertically in my flex container</p>
    </div>
</div>
```
