# Use these classes to build a flexbox container faster
<br><br>
# display rule and flex-direction rule
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-row</td>
    <td><code>display: flex;</code><br><code>flex-direction: row;</code></td>
  </tr>
  <tr>
    <td>sb-flex-rev-row</td>
    <td><code>display: flex;</code><br><code>flex-direction: row-reverse;</code></td>
  </tr>
  <tr>
    <td>sb-flex-col</td>
    <td><code>display: flex;</code><br><code>flex-direction: column;</code></td>
  </tr>
  <tr>
    <td>sb-flex-rev-col</td>
    <td><code>display: flex;</code><br><code>flex-direction: column-reverse;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row">
</div>
```
## Add these modifiers at the end of the previous classes to change flex-direction rule according to screen's width (higher priority than previous ones)
###  You can also decide to activate the display:flex rule only in a certain range of width
 <table>
  <thead>
        <tr><th>Modifier</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>-l</td>
    <td><code>992 <= width;</code></td>
  </tr>
  <tr>
    <td>-m</td>
    <td><code>600 <= width <= 992;</code></td>
  </tr>
  <tr>
    <td>-s</td>
    <td><code>width <= 600;</code></td>
  </tr>
</table>

**Examples:**
```html
<!-- This is a flexbox container only from 600px to 992px -->
<div class="sb-flex-row-m">
</div>
```
```html
<!-- This is a flexbox container with direction = row from 0px to 992px / direction = col from 992px -->
<div class="sb-flex-row sb-flex-col-l">
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass
<br>

<br>

# wrap, nowrap, wrap-reverse and flex-inline
## Add these classes to the flexbox container to change wrap direction and inline rules
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-inline</td>
    <td><code>display: inline-flex;</code></td>
  </tr>
  <tr>
    <td>sb-wrap</td>
    <td><code>flex-wrap: wrap;</code></td>
  </tr>
  <tr>
    <td>sb-rev-wrap</td>
    <td><code>flex-wrap: wrap-reverse;</code></td>
  </tr>
  <tr>
    <td>sb-nowrap</td>
    <td><code>flex-wrap: nowrap;</code></td>
  </tr>
</table>

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-rev-wrap sb-flex-inline">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-rev-wrap">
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
    <td><code>992 <= width;</code></td>
  </tr>
  <tr>
    <td>-m</td>
    <td><code>600 <= width <= 992;</code></td>
  </tr>
  <tr>
    <td>-s</td>
    <td><code>width <= 600;</code></td>
  </tr>
</table>
<br>

### Obtained rules will have more importance than those without modifiers, so you can use them together to avoid specifying a rule for each value of the width (example number 2)

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap-s sb-wrap-m sb-nowrap-l">
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-nowrap-l">
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass

<br><br>
# justify-content rule
## Add these classes to the flexbox container to change the justify-content rule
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
<div class="sb-flex-rev-row sb-nowrap sb-jc-space-ad">
    <div><div>
</div>
```
<br>

# align-items rule
## Add these classes to the flexbox container to change the align-items rule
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
<div class="sb-flex-rev-row sb-nowrap sb-ai-center">
    <div><div>
</div>
```
<br>

# align-content rule
## Add these classes to the flexbox container to change the align-content rule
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
<div class="sb-flex-rev-row sb-nowrap sb-ac-center">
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
    <td>sb-items-100</td>
    <td><code>flex: 1 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-items-90</td>
    <td><code>flex: 1 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-items-80</td>
    <td><code>flex: 1 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-items-70</td>
    <td><code>flex: 1 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-items-60</td>
    <td><code>flex: 1 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-items-50</td>
    <td><code>flex: 1 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-40</td>
    <td><code>flex: 1 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-items-third</td>
    <td><code>flex: 1 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-items-30</td>
    <td><code>flex: 1 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-items-quarter</td>
    <td><code>flex: 1 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-items-20</td>
    <td><code>flex: 1 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-items-sixth</td>
    <td><code>flex: 1 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-items-seventh</td>
    <td><code>flex: 1 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-items-eighth</td>
    <td><code>flex: 1 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-ninth</td>
    <td><code>flex: 1 1 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-items-10</td>
    <td><code>flex: 1 1 10%;</code></td>
  </tr>
  <tr>
    <td>sb-items-0-nogs</td>
    <td><code>flex: 1 1 0;</code></td>
  </tr>
  <tr>
  <tr>
    <td>sb-items-auto</td>
    <td><code>flex: 1 1 auto;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-items-sixth">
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
    <td>sb-items-100-nog</td>
    <td><code>flex: 0 1 100%;</code></td>
  </tr>
  <tr>
    <td>sb-items-90-nog</td>
    <td><code>flex: 0 1 90%</code></td>
  </tr>
  <tr>
    <td>sb-items-80-nog</td>
    <td><code>flex: 0 1 80%;</code></td>
  </tr>
  <tr>
    <td>sb-items-70-nog</td>
    <td><code>flex: 0 1 70%;</code></td>
  </tr>
  <tr>
    <td>sb-items-60-nog</td>
    <td><code>flex: 0 1 60%;</code></td>
  </tr>
  <tr>
    <td>sb-items-50-nog</td>
    <td><code>flex: 0 1 50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-40-nog</td>
    <td><code>flex: 0 1 40%;</code></td>
  </tr>
  <tr>
    <td>sb-items-third-nog</td>
    <td><code>flex: 0 1 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-items-30-nog</td>
    <td><code>flex: 0 1 30%;</code></td>
  </tr>
  <tr>
    <td>sb-items-quarter-nog</td>
    <td><code>flex: 0 1 25%;</code></td>
  </tr>
  <tr>
    <td>sb-items-20-nog</td>
    <td><code>flex: 0 1 20%;</code></td>
  </tr>
  <tr>
    <td>sb-items-sixth-nog</td>
    <td><code>flex: 0 1 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-items-seventh-nog</td>
    <td><code>flex: 0 1 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-items-eighth-nog</td>
    <td><code>flex: 0 1 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-ninth-nog</td>
    <td><code>flex: 0 1 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-items-10-nog</td>
    <td><code>flex: 0 1 10%;</code></td>
  </tr>
  <tr>
    <td>sb-items-0-nogs</td>
    <td><code>flex: 0 1 0;</code></td>
  </tr>
  <tr>
  <tr>
    <td>sb-items-auto-nog</td>
    <td><code>flex: 0 1 auto;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-items-sixth-nog">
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
    <td>sb-items-100-nos</td>
    <td><code>flex: 1 0 100%;</code></td>
  </tr>
  <tr>
    <td>sb-items-90-nos</td>
    <td><code>flex: 1 0 90%</code></td>
  </tr>
  <tr>
    <td>sb-items-80-nos</td>
    <td><code>flex: 1 0 80%;</code></td>
  </tr>
  <tr>
    <td>sb-items-70-nos</td>
    <td><code>flex: 1 0 70%;</code></td>
  </tr>
  <tr>
    <td>sb-items-60-nos</td>
    <td><code>flex: 1 0 60%;</code></td>
  </tr>
  <tr>
    <td>sb-items-50-nos</td>
    <td><code>flex: 1 0 50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-40-nos</td>
    <td><code>flex: 1 0 40%;</code></td>
  </tr>
  <tr>
    <td>sb-items-third-nos</td>
    <td><code>flex: 1 0 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-items-30-nos</td>
    <td><code>flex: 1 0 30%;</code></td>
  </tr>
  <tr>
    <td>sb-items-quarter-nos</td>
    <td><code>flex: 1 0 25%;</code></td>
  </tr>
  <tr>
    <td>sb-items-20-nos</td>
    <td><code>flex: 1 0 20%;</code></td>
  </tr>
  <tr>
    <td>sb-items-sixth-nos</td>
    <td><code>flex: 1 0 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-items-seventh-nos</td>
    <td><code>flex: 1 0 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-items-eighth-nos</td>
    <td><code>flex: 1 0 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-ninth-nos</td>
    <td><code>flex: 1 0 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-items-10-nos</td>
    <td><code>flex: 1 0 10%;</code></td>
  </tr>
  <tr>
    <td>sb-items-0-nogs</td>
    <td><code>flex: 1 0 0;</code></td>
  </tr>
  <tr>
  <tr>
    <td>sb-items-auto-nos</td>
    <td><code>flex: 1 0 auto;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-items-20-nos">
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
    <td>sb-items-100-nogs</td>
    <td><code>flex: 0 0 100%;</code></td>
  </tr>
  <tr>
    <td>sb-items-90-nogs</td>
    <td><code>flex: 0 0 90%</code></td>
  </tr>
  <tr>
    <td>sb-items-80-nogs</td>
    <td><code>flex: 0 0 80%;</code></td>
  </tr>
  <tr>
    <td>sb-items-70-nogs</td>
    <td><code>flex: 0 0 70%;</code></td>
  </tr>
  <tr>
    <td>sb-items-60-nogs</td>
    <td><code>flex: 0 0 60%;</code></td>
  </tr>
  <tr>
    <td>sb-items-50-nogs</td>
    <td><code>flex: 0 0 50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-40-nogs</td>
    <td><code>flex: 0 0 40%;</code></td>
  </tr>
  <tr>
    <td>sb-items-third-nogs</td>
    <td><code>flex: 0 0 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-items-30-nogs</td>
    <td><code>flex: 0 0 30%;</code></td>
  </tr>
  <tr>
    <td>sb-items-quarter-nogs</td>
    <td><code>flex: 0 0 25%;</code></td>
  </tr>
  <tr>
    <td>sb-items-20-nogs</td>
    <td><code>flex: 0 0 20%;</code></td>
  </tr>
  <tr>
    <td>sb-items-sixth-nogs</td>
    <td><code>flex: 0 0 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-items-seventh-nogs</td>
    <td><code>flex: 0 0 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-items-eighth-nogs</td>
    <td><code>flex: 0 0 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-items-ninth-nogs</td>
    <td><code>flex: 0 0 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-items-0-nogs</td>
    <td><code>flex: 0 0 0;</code></td>
  </tr>
  <tr>
    <td>sb-items-auto-nogs</td>
    <td><code>flex: 0 0 auto;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-items-sixth-nogs">
    <div>item<div>
    <div>item<div>
    <div>item<div>
</div>
```