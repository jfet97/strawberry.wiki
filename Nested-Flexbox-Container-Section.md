# What about nested flexbox?
<br><br>
# flex-display rule and flex-direction rule
## Add these classes to the flexbox container to automagically force flexbox items to become flexbox containers as well
<table>
  <thead>
        <tr><th>Class</th><th>Meaning for all items</th></tr>
  </thead>
  <tr>
    <td>sb-n-flex-row</td>
    <td><code>display: flex;</code><br><code>flex-direction: row;</code></td>
  </tr>
  <tr>
    <td>sb-n-flex-rev-row</td>
    <td><code>display: flex;</code><br><code>flex-direction: row-reverse;</code></td>
  </tr>
  <tr>
    <td>sb-n-flex-col</td>
    <td><code>display: flex;</code><br><code>flex-direction: column;</code></td>
  </tr>
  <tr>
    <td>sb-n-flex-rev-col</td>
    <td><code>display: flex;</code><br><code>flex-direction: column-reverse;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col">
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well</span></div>
</div>
```
<br>

## Add these modifiers at the end of the previous classes to change flex-direction rule according to screen's width (higher priority than previous ones)
### You can also decide to activate the display:flex rule only in a certain range of width

 <table>
  <thead>
        <tr><th>Modifier</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>-l</td>
    <td><code>1000 <= width;</code></td>
  </tr>
  <tr>
    <td>-m</td>
    <td><code>600 <= width <= 999;</code></td>
  </tr>
  <tr>
    <td>-s</td>
    <td><code>width <= 599;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col-m">
    <div><span>This div is a a flexbox item and a flexbox container as well only from 600px to 999px</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well only from 600px to 999px</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well only from 600px to 999px</span></div>
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col sb-n-flex-row-l">
    <div><span>This div is a a flexbox item and a flexbox container as well (col from 0px to 999px, row from 1000px)</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well (col from 0px to 999px, row from 1000px)</span></div>
    <div><span>This div is a a flexbox item and a flexbox container as well (col from 0px to 999px, row from 1000px)</span></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass
<br>

# wrap, nowrap, wrap-reverse and flex-inline
## Add these classes to the flexbox container to change wrap direction and inline rules for nested flexbox containers
<table>
  <thead>
        <tr><th>Class</th><th>Meaning for all items</th></tr>
  </thead>
  <tr>
    <td>sb-n-flex-inline</td>
    <td><code>display: inline-flex;</code></td>
  </tr>
  <tr>
    <td>sb-n-wrap</td>
    <td><code>flex-wrap: wrap;</code></td>
  </tr>
  <tr>
    <td>sb-n-rev-wrap</td>
    <td><code>flex-wrap: wrap-reverse;</code></td>
  </tr>
  <tr>
    <td>sb-n-nowrap</td>
    <td><code>flex-wrap: nowrap;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col sb-n-rev-wrap"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```
<br>

## Add these modifiers at the end of the previous classes to change wrap rule and flex-inline according to screen's width 
 <table>
  <thead>
        <tr><th>Modifier</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>-l</td>
    <td><code>1000 <= width;</code></td>
  </tr>
  <tr>
    <td>-m</td>
    <td><code>600 <= width <= 999;</code></td>
  </tr>
  <tr>
    <td>-s</td>
    <td><code>width <= 599;</code></td>
  </tr>
</table>
<br>

### Obtained rules will have more importance than those without modifiers, so you can use them together to avoid specifying a rule for each value of the width (example number 2)

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col sb-n-wrap-s sb-n-wrap-m sb-n-nowrap-l"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col sb-n-wrap sb-n-nowrap-l"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass


**What if you need a nested flexbox container different from others?** <br>You can override general nested flexbox rules simply adding one of the main flexbox container classes to it.


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-n-flex-col sb-n-wrap"> 
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
    <div class="sb-flex-row sb-nowrap"><span>This div is a flexbox item and a flexbox container as well, with his own rules</span></div>
    <div><span>This div is a flexbox item and a flexbox container as well</span></div>
</div>
```
<br>


### You can override all nested flexbox rules in this way!
<br><br>


# justify-content rule
## Add these classes to the flexbox container to change the justify-content rule for nested flexbox containers
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-n-jc-flex-start</td>
    <td><code>justify-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-flex-end</td>
    <td><code>justify-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-center</td>
    <td><code>justify-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-space-bn</td>
    <td><code>justify-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-space-ad</td>
    <td><code>justify-content: space-around;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-initial</td>
    <td><code>justify-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-n-jc-inherit</td>
    <td><code>justify-content: flex-inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-n-flex-row sb-n-nowrap sb-n-jc-space-ad">
    <div><div>
</div>
```
<br>

# align-items rule
## Add these classes to the flexbox container to change the align-items rule for nested flexbox containers
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-n-ai-stretch</td>
    <td><code>align-items: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-center</td>
    <td><code>align-items: center;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-flex-start</td>
    <td><code>align-items: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-flex-end</td>
    <td><code>align-items: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-baseline</td>
    <td><code>align-items: baseline;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-initial</td>
    <td><code>align-items: initial;</code></td>
  </tr>
  <tr>
    <td>sb-n-ai-inherit</td>
    <td><code>align-items: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-n-flex-row sb-nowrap sb-n-ai-center">
    <div><div>
</div>
```
<br>

# align-content rule
## Add these classes to the flexbox container to change the align-content rule for nested flexbox containers
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-n-ac-stretch</td>
    <td><code>align-content: stretch;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-center</td>
    <td><code>align-content: center;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-flex-start</td>
    <td><code>align-content: flex-start;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-flex-end</td>
    <td><code>align-content: flex-end;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-space-bn</td>
    <td><code>align-content: space-between;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-space-ad</td>
    <td><code>align-content: space-around</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-initial</td>
    <td><code>align-content: initial;</code></td>
  </tr>
  <tr>
    <td>sb-n-ac-inherit</td>
    <td><code>align-content: inherit;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-n-flex-row sb-n-nowrap sb-n-ac-space-bn">
    <div><div>
</div>
```