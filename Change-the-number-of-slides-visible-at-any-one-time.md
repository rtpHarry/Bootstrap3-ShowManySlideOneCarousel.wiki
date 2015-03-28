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

## CSS / Less