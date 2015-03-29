By default the code shows 4 panels on desktop (2 on tablet and 1 on mobile). You can change these though by tweaking a few of the key values.

My aim for this project was to make it easy for developers to see how it works and what was needed to be done so it could be customised. This is why it isn't packaged up as a strict 4 panel slider plugin. You need to make changes in the html, css and js to enable the carousel to show a different number of panels.

## A primer on how this works

The best thing to do is to open up the [CodePen](http://codepen.io/rtpHarry/pen/YPBydd/), sign up or in and the Fork a copy of it using the button along the top.

When you are looking at the four panels sliding across your screen, one by one, you are actually looking at a row of clones. When the script starts up it finds the first `.item` and clones the next three items contents into it. Then it repeats that process for every `.item`. 

The animation you see is the two panels moving 25% over. At this point the original `.item` has moved off the screen. The three leftover clones can be hidden and because they lined up perfectly with the new slide underneath you can't even tell.

Right click on one of the slides, choose Inspect and you will see whats going on.

## HTML

In the example you see that each slide has markup like this:

    <div class="item">
      <div class="col-xs-12 col-sm-6 col-md-3">
        <a href="#"><img src="http://placehold.it/500/002d5a/fff/&amp;text=2" class="img-responsive"></a>
      </div>
    </div>

Bootstrap has 12 columns so `col-md-3` means you fit: 

    12 columns / 3 column wide slide = 4 columns will fit on the desktop view

The same calculations hold true for the `col-sm-6`; it fits two columns per view on tablets and `col-sm-12` fits one full width column on mobile.

Lets change it so we see 6 slides on desktop, 3 on tablet and still a simple 1 on mobile:

    12 / 6 = col-md-2
    12 / 3 = col-sm-4
    12 / 1 = col-sm-12

In the html pane, find all the classes in the `#carousel123` carousel that look like this:

    <div class="col-xs-12 col-sm-6 col-md-3">

and change them to this:

   <div class="col-xs-12 col-sm-4 col-md-2">

As you copy and paste this don't forget that one of the `.item`s has to have an `.active` class or Bootstrap won't like it. I have already set this on the first `.item` so make sure you don't copy over it.

> Side note: The clone actually clones the `:first-child` of what's inside the `.item`. If you change this totally for your own site then make sure you wrap each slide in a container or it might not clone everything correctly.

At this point I have a block of carousel markup that looks like this:

      <div class="carousel carousel-showmanymoveone slide" id="carousel123">
        <div class="carousel-inner">
          <div class="item active">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/0054A6/fff/&amp;text=1" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/002d5a/fff/&amp;text=2" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/d6d6d6/333&amp;text=3" class="img-responsive"></a></div>
          </div>          
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/002040/eeeeee&amp;text=4" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/0054A6/fff/&amp;text=5" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/002d5a/fff/&amp;text=6" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/eeeeee&amp;text=7" class="img-responsive"></a></div>
          </div>
          <div class="item">
            <div class="col-xs-12 col-sm-4 col-md-2"><a href="#"><img src="http://placehold.it/500/40a1ff/002040&amp;text=8" class="img-responsive"></a></div>
          </div>
        </div>
        <a class="left carousel-control" href="#carousel123" data-slide="prev"><i class="glyphicon glyphicon-chevron-left"></i></a>
        <a class="right carousel-control" href="#carousel123" data-slide="next"><i class="glyphicon glyphicon-chevron-right"></i></a>
      </div>

## CSS / Less
Ok let's take a tour of the markup this project uses. There are a quite a few lines but they mostly just repeat the same things for different responsive widths. The code is mobile-first, like Bootstrap. The mobile version uses 100% width so it doesn't actually need any rules. Then comes the `@screen-sm-min` 768px rules, followed by the `@screen-md-min` 992px and above rules.

Lets do the 992px first as it's what we did last time. The 

## JavaScript

## Namespacing your creation
At the top of the Less file it wraps all of the styles in a `.carousel-showmanymoveone`. Originally I did this so that the code wouldn't clash with other Bootstrap carousels that you might have on the page. Now that you have customised this code to show six move one we should do the same namespacing here - so that you (or your users) don't clash with the original show four move one carousel.

1. Less: Rename the `.carousel-showmanymoveone` to whatever you like eg `.carousel-showsixmoveone` (line 1 in the sample)
1. JS: Rename the single instance of `.carousel-showmanymoveone` to your new name (line 10 in the sample)
1. HTML: Rename the single instance of `.carousel-showmanymoveone` that wraps your carousel (line 12 in the sample)

