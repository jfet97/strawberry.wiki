# order rule
## Add this classes to an item to change order rule

<table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-order-0</td>
    <td><code>order: 0;</code></td>
  </tr>
  <tr>
    <td>sb-order-1</td>
    <td><code>order: 1;</code></td>
  </tr>
  <tr>
    <td>sb-order-2</td>
    <td><code>order: 2;</code></td>
  </tr>
  <tr>
    <td>sb-order-3</td>
    <td><code>order: 3;</code></td>
  </tr>
  <tr>
    <td>sb-order-4</td>
    <td><code>order: 4;</code></td>
  </tr>
  <tr>
    <td>sb-order-5</td>
    <td><code>order: 5;</code></td>
  </tr>
  <tr>
    <td>sb-order-6</td>
    <td><code>order: 6;</code></td>
  </tr>
  <tr>
    <td>sb-order-7</td>
    <td><code>order: 7;</code></td>
  </tr>
  <tr>
    <td>sb-order-8</td>
    <td><code>order: 8;</code></td>
  </tr>
  <tr>
    <td>sb-order-9</td>
    <td><code>order: 9;</code></td>
  </tr>
  <tr>
    <td>sb-order-10</td>
    <td><code>order: 10;</code></td>
  </tr>
</table>


**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row sb-wrap">
    <div class="sb-order-2"></div>
    <div></div>
    <div class="sb-order-1"></div>
</div>
```
<br>

## Add these modifiers at the end of the previous classes to change order rule according to screen's width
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
<div class="sb-flex-row sb-wrap">
    <div class="sb-order-2-s sb-order-2-m sb-order-1-l"></div>
    <div></div>
    <div class="sb-order-1-s sb-order-1-m sb-order-2-l"></div>
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row sb-wrap">
    <div class="sb-order-2 sb-order-1-l"></div>
    <div></div>
    <div class="sb-order-1 sb-order-2-l"></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass
<br><br>

## Helpers (with higher priority than previous ones):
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
<div class="sb-flex-row sb-wrap">
    <div class="sb-last-item"></div>
    <div></div>
    <div></div>
</div>
```
<br>

## Add these modifiers at the end of the previous two classes to change order rule according to screen's width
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
<div class="sb-flex-row sb-wrap">
    <div></div>
    <div class="sb-last-item-s sb-last-item-m sb-first-item-l"></div>
    <div></div>
</div>
```
```html
<!-- This is a flexbox container -->
<div class="sb-flex-row sb-wrap">
    <div></div>
    <div class="sb-last-item sb-first-item-l"></div>
    <div></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass
<br><br>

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
<div class="sb-flex-row sb-wrap sb-ac-flex-end">
    <div class="sb-as-flex-start"></div>
    <div></div>
    <div></div>
</div>
```
<br><br>

## following rules' priority levels if used on the same item:
  1. general rules + modifiers (-l -m -s)
  2. helpers section 1
  3. helpers section 2
  4. general rules 
<br>

# flex-basis rule (priority: 4)
## Add these classes to change the dimension of an item
 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-basis-100</td>
    <td><code>flex-basis: 100%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-90</td>
    <td><code>flex-basis: 90%</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-80</td>
    <td><code>flex-basis: 80%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-70</td>
    <td><code>flex-basis: 70%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-60</td>
    <td><code>flex-basis: 60%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-50</td>
    <td><code>flex-basis: 50%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-40</td>
    <td><code>flex-basis: 40%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-third</td>
    <td><code>flex-basis: 33.3333%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-30</td>
    <td><code>flex-basis: 30%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-quarter</td>
    <td><code>flex-basis: 25%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-20</td>
    <td><code>flex-basis: 20%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-sixth</td>
    <td><code>flex-basis: 16.6666%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-seventh</td>
    <td><code>flex-basis: 14.2857%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-eighth</td>
    <td><code>flex-basis: 12.50%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-ninth</td>
    <td><code>flex-basis: 11.1111%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-10</td>
    <td><code>flex-basis: 10%;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-0</td>
    <td><code>flex-basis: 0;</code></td>
  </tr>
  <tr>
    <td>sb-flex-basis-auto</td>
    <td><code>flex-basis: auto;</code></td>
  </tr>
</table>

**Example:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-nowrap sb-items-sixth">
    <div>item<div>
    <div class="sb-flex-basis-10">item<div>
    <div>item<div>
</div>
```

## Add these modifiers at the end of the previous classes to change flex-basis rule according to screen's width (priority: 1)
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

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-items-sixth">
    <div></div>
    <div class="sb-flex-basis-10-s sb-flex-basis-20-m sb-flex-basis-50-l"></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass

<br><br>


# flex-grow rule (priority: 4)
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
<div class="sb-flex-rev-row sb-nowrap sb-items-50">
    <div>item<div>
    <div class="sb-flex-grow-6">item<div>
    <div>item<div>
</div>
```

## Add these modifiers at the end of the previous classes to change flex-grow rule according to screen's width (priority: 1)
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

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-items-sixth">
    <div></div>
    <div class="sb-flex-grow-1-s sb-flex-grow-1-m sb-flex-basis-3-l"></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass
<br><br>

# flex-shrink rule (priority: 4)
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
<div class="sb-flex-rev-row sb-nowrap sb-items-60">
    <div>item<div>
    <div class="sb-flex-shrink-3">item<div>
    <div>item<div>
</div>
```

## Add these modifiers at the end of the previous classes to change flex-shrink rule according to screen's width (priority: 1)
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

**Examples:**
```html
<!-- This is a flexbox container -->
<div class="sb-flex-rev-row sb-wrap sb-items-sixth">
    <div></div>
    <div class="sb-flex-shrink-1-s sb-flex-shrink-2-m sb-flex-shrinks-1-l"></div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass

<br><br>

# helpers section 1 (priority: 2)

 <table>
  <thead>
        <tr><th>Class</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-flex-10</td>
    <td><code>flex: 10 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-9</td>
    <td><code>flex: 9 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-8</td>
    <td><code>flex: 8 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-7</td>
    <td><code>flex: 7 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-6</td>
    <td>s<code>flex: 6 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-5</td>
    <td><code>flex: 5 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-4</td>
    <td><code>flex: 4 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-3</td>
    <td><code>flex: 3 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-2</td>
    <td><code>flex: 2 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-1</td>
    <td><code>flex: 1 1 0</code></td>
  </tr>
  <tr>
    <td>sb-flex-initial<br>sb-flex-0-auto<br>sb-flex-0-1-auto</td>
    <td><code>flex: 0 1 auto</code></td>
  </tr>
  <tr>
    <td>sb-flex-auto<br>sb-flex-1-1-auto</td>
    <td><code>flex: 1 1 auto</code></td>
  </tr>
  <tr>
    <td>sb-flex-none<br>sb-flex-0-0-auto</td>
    <td><code>flex: 1 1 auto</code></td>
  </tr>
  
</table>




## fourth (optional) -> choose the width range
 <table>
  <thead>
        <tr><th>Slice</th><th>Meaning</th></tr>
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

## Rules using width modifiers are more important than those without 

**Example:**
```html
<!-- This is a flexbox container with a general rule: sb-items-20-nog -->
<div class="sb-flex-rev-row sb-nowrap sb-items-20-nog"> 
    <div>only this item will follow the general rule<div>
    <div class="sb-0-1-30-s sb-0-1-30-m sb-0-1-50-l">from 992px upwards I am bigger<div>
    <div class="sb-0-1-50-s sb-0-1-50-m sb-0-1-30-l">from 992px upwards I am smaller<div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass

<br><br>

# helpers section 2 (priority: 3), you can built your own:
## first -> add the prefix
 <table>
  <thead>
        <tr><th>Slice</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>sb-</td>
    <td>strawberry prefix</td>
  </tr>
</table>

## second -> choose flex-grow and flex-shrink
 <table>
  <thead>
        <tr><th>Slice</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>0-0-</td>
    <td><code>flex-basis: 0</code><br><code>flex shrink: 0</code></td>
  </tr>
  <tr>
    <td>0-1-</td>
    <td><code>flex-basis: 0</code><br><code>flex shrink: 1</code></td>
  </tr>
  <tr>
    <td>1-0-</td>
    <td><code>flex-basis: 1</code><br><code>flex shrink: 0</code></td>
  </tr>
  <tr>
    <td>1-1-</td>
    <td><code>flex-basis: 1</code><br><code>flex shrink: 1</code></td>
  </tr>
</table>

## third -> choose flex-basis
 <table>
  <thead>
        <tr><th>Slice</th><th>Meaning</th></tr>
  </thead>
  <tr>
    <td>100-</td>
    <td><code>flex-basis: 100%;</code></td>
  </tr>
  <tr>
    <td>90-</td>
    <td><code>flex-basis: 90%;</code></td>
  </tr>
  <tr>
    <td>80-</td>
    <td><code>flex-basis: 80%;</code></td>
  </tr>
  <tr>
    <td>70-</td>
    <td><code>flex-basis: 70%;</code></td>
  </tr>
  <tr>
    <td>60-</td>
    <td><code>flex-basis: 60%;</code></td>
  </tr>
  <tr>
    <td>50-</td>
    <td><code>flex-basis: 50%;</code></td>
  </tr>
  <tr>
    <td>40-</td>
    <td><code>flex-basis: 40%;</code></td>
  </tr>
  <tr>
    <td>third-</td>
    <td><code>flex-basis: 33.3333%;</code></td>
  </tr>
  <tr>
    <td>quarter-</td>
    <td><code>flex-basis: 25%;</code></td>
  </tr>
  <tr>
    <td>20-</td>
    <td><code>flex-basis: 20%;</code></td>
  </tr>
  <tr>
    <td>sixth-</td>
    <td><code>flex-basis: 16.6666%;</code></td>
  </tr>
  <tr>
    <td>seventh-</td>
    <td><code>flex-basis: 14.2857%;</code></td>
  </tr>
  <tr>
    <td>eighth-</td>
    <td><code>flex-basis: 12.5%;</code></td>
  </tr>
  <tr>
    <td>ninth-</td>
    <td><code>flex-basis: 11.1111%;</code></td>
  </tr>
  <tr>
    <td>10-</td>
    <td><code>flex-basis: 10%;</code></td>
  </tr>
  <tr>
    <td>0-</td>
    <td><code>flex-basis: 0;</code></td>
  </tr>
  <tr>
    <td>auto-</td>
    <td><code>flex-basis: auto;</code></td>
  </tr> 
</table>

## fourth (optional) -> choose the width range
 <table>
  <thead>
        <tr><th>Slice</th><th>Meaning</th></tr>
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

## Rules using width modifiers are more important than those without 

**Example:**
```html
<!-- This is a flexbox container with a general rule: sb-items-20-nog -->
<div class="sb-flex-rev-row sb-nowrap sb-items-20-nog"> 
    <div>only this item will follow the general rule<div>
    <div class="sb-0-1-30-s sb-0-1-30-m sb-0-1-50-l">from 992px upwards I am bigger<div>
    <div class="sb-0-1-50-s sb-0-1-50-m sb-0-1-30-l">from 992px upwards I am smaller<div>
</div>
```
### You can change breakpoints -> sass/data/_breakpoints.sass