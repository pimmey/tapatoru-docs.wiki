## Cases clipped shapes with animated gradient background
One of the most beautiful components of this theme and it's incredibly easy to use and customise. First of, you start with Material grid, then create a block based square which will contain only the gradient block. Long story short, this is the structure you're gonna need to use:
```html
<div class="row push-row">
    <div class="col s12 m8 l3">
        <a class="square triangle-clip" href="#/cases/gallery" style="background-image: url(./assets/images/work/ice-cream.png)">
            <div class="gradient-block blue-gradient"></div>
        </a>
    </div>
    ...
</div>
```

Note, you can use the following classes that correspond to the clipped shapes:
- `.triangle-clip`
- `.triangle-reverse-clip`
- `.rhombus-clip`
- `.x-clip`
- `.rabbet-clip`
- `.pentagon-clip`
- `.heptagon-clip`
- `.parallelogram-clip`
- `.bevel-clip`
- `.trapezoid-clip`

You can also create your own shapes using [Clippy](http://bennettfeely.com/clippy/).

## Service icons with gradient
This theme features a lot of gradients and so do the service icons. It's extremely simple to customise those. You're gonna need to follow this structure:
```html
<div class="col s12 m8 l3">
    <i class="icon-basic-heart blue-gradient"></i> <!-- Note the .blue-gradient class -->
    <div class="service-title">Heartly solutions</div>
    <div class="service-description">Lights great darkness fourth bring seed fruit together.</div>
</div>
```

We've created a useful [mapping for the Linea icons](http://linea.pimmey.com).

## Price box
```html
<div class="col s12 l4">
    <div class="price-box">
        <h4>Beginner</h4>
        <div class="price purple-gradient">$19/mo</div> <!-- note .purple-gradient class -->
        <div class="divider flow-text"></div>
        <ul class="flow-text">
            <li>5 users<span class="info tooltipped" data-position="right" data-delay="50" data-tooltip="The number of allowed users">?</span></li>
            <li>Optimisation</li>
            <li>Caching</li>
            <li>Automation<span class="info tooltipped" data-position="top" data-delay="50" data-tooltip="Involves Gulp commands">?</span></li>
            <li>Validation</li>
            <li>Linting</li>
            <li>&mdash;</li>
            <li>&mdash;</li>
        </ul>
        <a class="btn-large btn-flat waves-effect waves-dark">Buy</a>
    </div>
</div>
```

Tooltips must be initialised:
```js
$('.tooltipped').tooltip({
    delay: 50
});
```

## FAQ [accordion](http://materializecss.com/collapsible.html#accordion)
```html
<ul class="collapsible flow-text" data-collapsible="accordion">
    <li>
        <div class="collapsible-header active"><!-- Class .active will open the default tab -->
            <span class="grey-text text-lighten-2">&mdash;&nbsp;</span> Is the starter pack really free?
        </div>
        <div class="collapsible-body">
            <p>A cattle she’d creepeth. That light make. Void two they’re, can’t us don’t creepeth. Fruitful there herb from signs she’d created whales them. Lights which face. Divided they’re first. Dry wherein own itself green it.</p>
        </div>
    </li>
</ul>
```

And the Javascript initialisation:
```js
$('.collapsible').collapsible({
    accordion: false
});
```

## Team member
You can clip team member photos, too! As well as adding the gradient, of course:
```html
<div class="col s12 m8 l3">
    <figure class="triangle-clip"> <!-- figure with the clip class -->
        <img class="responsive-img" src="./assets/images/team/annie.jpg" alt="Annie" />
        <div class="square purple-gradient"></div> <!-- add the gradient class to the square div -->
    </figure>
    <div class="name flow-text">Annie</div>
    <div class="title grey-text text-lighten-1">CEO</div>
</div>
```

## Philosophy [tabs](http://materializecss.com/tabs.html)
To create tabs, use the following structure:
```html
<div class="col s12">
    <ul class="tabs">
        <li class="tab col s4 m3 l2">
            <a href="#philosophy-1">
                <h5>Discover</h5>
                <span class="philosophy-number">1</span> <!-- this is needed for smaller screens, when the title is too wide -->
            </a>
        </li>
        ...
    </ul>
</div>
<div class="tab-contents">
    <div id="philosophy-1" class="col s12">
        <h5>Discover</h5>
        <p class="flow-text">Two for make behold form creature image She’d, waters forth, itself Blessed morning so sea midst, in tree make i bring sixth moved darkness bearing. Meat itself light created spirit under sea man.</p>
    </div>
    ...
</div>
```
Tabs also require initiation:
```js
$('ul.tabs').tabs();
```