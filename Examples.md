# Here some useful examples of how powerful this small framework is
<br><br>
## Responsive cards (youtube video)
[![responsive cards](https://img.youtube.com/vi/3_wwnVdvEJc/0.jpg)](https://www.youtube.com/watch?v=3_wwnVdvEJc)

### Strawberry's Code Used

```html
<div class="sb-flex-row sb-wrap sb-ai-center sb-jc-space-ad sb-items-20-nogs sb-n-flex-col sb-n-ai-center">
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
    <div><img src="" alt=""><span></span></div>
</div>
```

Click [here](https://github.com/jfet97/strawberry/tree/master/docs/examples/responsive-cards) to view the code.
You can try it [here](https://jfet97.github.io/strawberry/examples/responsive-cards/index2.html).
<br><br>
## Navbar (youtube video)
[![responsive cards](https://img.youtube.com/vi/RZ1gASZ2PkY/0.jpg)](https://www.youtube.com/watch?v=RZ1gASZ2PkY)

### Strawberry's Code Used

```html
<ul class="sb-flex-row sb-wrap sb-nowrap-l">
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>
    <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><span></span></li>

    <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><span></span></li>
    <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><span></span></li>
    <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><span></span></li>
    <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><span></span></li>
</ul>
```

Click [here](https://github.com/jfet97/strawberry/tree/master/docs/examples/navbar) to view the code.
You can try it [here](https://jfet97.github.io/strawberry/examples/navbar/index.html).
<br><br>
## Mobile reordering
<img alt="strawberry-css logo" src="https://github.com/jfet97/strawberry/blob/master/docs/examples/mobile-reordering/tablet-pc.png" height="350px">
<img alt="strawberry-css logo" src="https://github.com/jfet97/strawberry/blob/master/docs/examples/mobile-reordering/mobile.png" height="350px">




### Strawberry's Code Used

```html
<div class="sb-flex-col-s">

    <header class="sb-order-1-s">
        <h1></h1>
    </header>

    <nav class="sb-order-0-s">

        <!-- Here like navbar example -->
        <ul class="sb-flex-row sb-wrap sb-nowrap-l">

            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>
            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>
            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>
            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>
            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>
            <li class="sb-flex-basis-100-s sb-flex-basis-50-m sb-flex-grow-3-l"><a href="#"></a></li>

            <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><a href=""><i></i></a></li>
            <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><a href=""><i></i></a></li>
            <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><a href=""><i></i></a></li>
            <li class="sb-flex-basis-50-s sb-flex-basis-quarter-m sb-flex-grow-1-l"><a href=""><i></i></a></li>
     
        </ul>
    </nav>

    <section class="sb-order-4-s">
        <img src="">
    </section>

    <section class="sb-order-2-s">
      <p></p>
      <p></p>
    </section>

    <section class="sb-order-3-s">
      <form>
        <input type="" placeholder="">
        <input type="" placeholder="">
        <input type="" value="">
      </form>
    </section>

    <footer class="sb-last-item">
      <p></p>
    </footer>

</div>
```

Click [here](https://github.com/jfet97/strawberry/tree/master/docs/examples/mobile-reordering) to view the code.
You can try it [here](https://jfet97.github.io/strawberry/examples/mobile-reordering/index.html).
<br><br>
## Slider navbar
<img alt="strawberry-css logo" src="https://github.com/jfet97/strawberry/blob/master/docs/examples/slider/pic.png" height="350px">




### Strawberry's Code Used

```html
<nav>
    <ul class="sb-flex-row sb-nowrap sb-n-flex-row">
       
        <li class="sb-n-flex-row sb-flex-1">
            <a class="sb-ai-center" href="#"><span></span></a>
        </li>
        
        <li class="sb-n-flex-row sb-flex-2">
            <a class="sb-ai-center" href="#"><span></span></a>
        </li>
        
        <li class="sb-n-flex-row sb-flex-2">
            <a class="sb-ai-center" href="#"><span></span></a>
        </li>
       
        <li class="sb-n-flex-row sb-flex-2">
            <a class="sb-ai-center" href="#"><span></li>   
     
        <li class="sb-n-flex-row sb-flex-2">
            <a class="sb-ai-center" href="#"><span></span></a>
        </li>
        
        <li class="sb-n-flex-row sb-flex-1">
          <a class="sb-ai-center" href="#"><span></span></a>
        </li>

    </ul>
/nav>
```

Click [here](https://github.com/jfet97/strawberry/tree/master/docs/examples/slider) to view the code.
You can try it [here](https://jfet97.github.io/strawberry/examples/slider/index.html).
