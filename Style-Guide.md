Note: This is the Style Guide that we (loosely) try to apply to new or revised models in the NetLogo Models Library. It is intended for internal CCL use (and, as such, written in a somewhat informal style) but may hopefully be useful to general NetLogo users.

***

(Please also see the separate [Coding Guidelines](https://github.com/NetLogo/models/wiki/Coding-Guidelines) page.)

# Filename & punctuation

* Hyphens and apostrophes are OK. Slashes and colons are not.

##   Word order

* Name closely related models so they alphabetize together, even if makes the names read oddly. So for example: GasLab Gas in a Box, GasLab Free Gas, CA 1D Elementary, CA 1D Totalistic, etc.

## Capitalization & spacing

Correct: `My Amazing Model.nlogo`

Incorrect: `my amazing model.nlogo`, `My amazing model.nlogo`, `MyAmazingModel.nlogo`

## 3D

All 3D models should have "3D" (and not "3-D") at the end of the name.

# Code examples

When making a code example, here are some guidelines to follow:

* they should be simple and only explain one thing
* in the info tab, be sure to explain what this code could/should be used for
* in the info tab, be sure to give an adequate description of the problem this code example solves
* the code example should do something (not necessarily anything useful)
* maybe have short amounts of code in buttons (using the code as the label)
* a good code example will have references to models in the Models Library
* you don't necessarily have to have all the sections of a normal info tab — you can leave out some, even most sections, depending on how much there is to say
* a good code example is (at least a little bit) fun!

## Compare to other sources

Are there other implementations of the same or similar rules out there on the web? It might be worth checking this model against those, too.

Is there a book or paper that describes how the model is supposed to work and what the results are supposed to be? If so, checking it against that would be good.

## Stopping the go button

Does the model have a natural stopping point, for example, when all the turtles are dead? If so, the "go" button should unpress itself if the model reaches that point, using the `stop` command.
If the "go" button uses `stop` to stop itself, the stopping check should be at the top of the `go` procedure, not the bottom.

This is wrong:
```
to go
  ask turtles [ ... ]
  if not any? turtles [ stop ]
end
```
Do this instead:
```
to go
  if not any? turtles [ stop ]
  ask turtles [ ... ]
end
```

That way even if the user tries to press "go" again, nothing will happen. They shouldn't be able to force the model to step forward by repeatedly pressing "go" (especially since in some models that might cause bad behavior, such as a runtime error).

There is a second reason the stop condition must come first in the procedure, which is that is how BehaviorSpace expects it to be if you want the `stop` command in the `go` procedure to stop a BehaviorSpace model run and still have the final state of the model included in the results.
Not all models have natural stopping conditions (such as all the turtles being dead) — many models just run forever and therefore have no need for added code like this.

## All slider combinations work

Some models have setup procedures that take values from several sliders. In the past, modelers have written procedures that cause run-time errors for certain combinations of the slider values. The modelers missed these combinations, because there were so many possible combinations. If you are concerned that the model you are checking could have such a problem, one way to go about it is to run the model through BehaviorSpace, making sure that all the slider combinations are covered.

## HubNet Setup

`hubnet-reset` should only be called in `startup` not in `setup`. `setup` should not destroy any information needed to communicate with clients. If the teacher needs to kick out all the client s/he can use the RESET-INTERFACE button in the Control Center which you may want to point out in the info tab.

# Interface tab

## Layout

Vertically, settings that only affect SETUP should come first, followed by SETUP and GO, followed by settings that are OK to change while the model is running. The idea is to put the controls in the same order the user will use them.

Try to lay things out in such a way that if the user wants to make the world and/or view bigger, they won't have to rearrange a bunch of stuff. This usually means avoiding putting stuff to the right or bottom of the view. (Not a hard and fast rule.)

## Snap to grid

NetLogo includes a "snap to grid" feature, under the Edit menu. Use this when creating or moving GUI widgets. This makes it easier to ensure that widgets are of the same size, or that they're aligned. The settings is saved with the model.

Keep in mind, however, that ["snap to grid" doesn't work when zoomed in](https://github.com/NetLogo/NetLogo/issues/296), so you may want to press <kbd>Ctrl</kbd><kbd>0</kbd> before moving widgets around.

## Remove custom speed sliders

Remove any "speed" or "slowdown" slider or switch that uses every or wait to slow the model down, since NetLogo has a built-in speed slider.

## Ticks

If the model predates NetLogo 4.0, it may use a global variable instead of the built-in tick counter to keep track of time. Use the built-in tick counter instead. If there was a monitor for the variable, you can get rid of it.

Almost any model should use the tick counter, even if the model doesn't do anything with it besides increment it. In almost every model, it is useful to the user to know how much time has passed (or even just to be able to see that time *is* passing).

If you're sure you don't want the model to use the tick counter (for example, in a game), then use the Settings button to hide it.

If the model uses some other unit of time besides ticks, use the Settings button to change the tick counter to read "days" or "weeks" or whatever instead of "ticks".

## Tick-based updates

The `tick` command always goes at the end of your `go` procedure, never at the beginning.
Nearly every model in Sample Models uses tick-based updates. Don't use continuous updates unless you know exactly what you're doing and have a specific reason to. (You should probably talk to the devel team about it to be really sure.)

Some reasons you might want to use continuous updates:

- Model has only once buttons, many code examples. And even then, those models can usually be made to use tick-based updated.
- Model is turtle-forever-button based, like Termites, and therefore can't use ticks (very rare).
- Model doesn't really have a concept of time passing, e.g. Voronoi, and displaying intermediate state isn't a problem.

(feel free to add to this list if you know more reasons)

If you are considering using continuous updates in order to get animation to happen between ticks, usually you should stick with tick-based updates but use the `display` command to request additional updates in order to make the animation visible.

If you use tick-based updates, you may need to use the `display` command in some buttons. For example, in the Life model, the "add cells" and "remove cells" buttons use `display` so the user can see the cells they are adding and removing even though the tick counter is not advancing.

## Slider units

Use the "units" slot in sliders if appropriate to indicate what units the slider is in.

## Naming

Name sliders and switches like this: `leopard-spot-count`, and not like `leopardspotcount` or `leopardSpotCount` or `leopard_spot_count`.

Switches (like all boolean variables) should have names ending in question marks, like this: `grow-grass?`.

Buttons and monitor allow a bit more flexibility in naming, since they have a separate "Display name" that can be different from the procedure called or the variable watched. Two main rules regarding those:

- Don't leave dashes in the display name: e.g., if you're monitoring a variable called `maximum-speed`, use "maximum speed" (or "Maximum Speed") as the display name.

- We don't have a single standard regarding capitalization. A button or monitor can be capitalized ("Maximum Speed") or not ("maximum speed"). The two rules we _do_ have are:
  - Be consistent. Within the same model, either capitalize everything or nothing.
  - Never use ALL CAPS.

## Widget sizing

Don't make widgets just-barely-wide-enough to display the text on them; leave some extra width, to allow for the different fonts on different operating systems. (You don't need to leave extra space between widgets, only inside widgets.) (If you want to really sure the text fits, the VM with the largest font seems to be on Linux, so you may want to test your model on that.)

## Monitors

Set the number of decimal places in monitors appropriately. (The default is 3, but in many cases 1 or 2 would be more appropriate.)

## Turtle shapes

All shapes need names. There's no need to end shape names in "-shape", like "circle-shape"; just say "circle".

## Position of 2D view

Put the 2D view on the top right, so it can easily be made larger without covering other widgets. It's best not to put anything to the right or below the view (although for some models with very crowded interfaces sometimes we throw up our hands and do it anyway). If you must, you can put some interface items above the view, but this is unorthodox and shouldn't be done unless you really feel you need to.

When deciding on the overall window size, it's best if everything can fit on a 1024x768 display. Remember to leave some room for taskbar, dock, menubar, etc. If fitting comfortably within 1024x768 is impossible, then you should consider what will happen when the interface tab becomes scrollable and position widgets appropriately.

## View not used?

If the model doesn't use the view, it's OK to make the view very short by setting screen-edge-y to 0, but don't try to make it super narrow by setting screen-edge-x to something tiny. It's better to let the 2D view have a reasonably normal width so there's room for the tick counter and so on. In the applet, the speed slider is in the gray strip at the top of the view, so that's another reason not to make it very narrow.

## Patch size

Make the patch size a round number (e.g. 10.0 not 10.7). This can make the 2D view look a little nicer.

## Communicating with the user

If the model needs to tell the user that something has gone wrong, use user-message. If you use show or print, the user might not see it because they might have hidden the command center.
If the model wants to print messages from time to time as it runs, it should use output-print (and/or the other output- commands). Add an Output area to the interface for the output to show up in. Doing so has several advantages:

* If the model is used as an applet (and every public model in our library can be run from our website as an applet), the Output area will be included, so the output will be visible. NetLogo applets don't have command centers.

* The output will be visible even if the user has hidden the command center.

* You can give the output a fairly narrow area of the screen if you want, whereas the command center is always the full width of the window.

### Avoid HTML in `user-message` dialogs

It may look good on your own computer, but there is a very high chance that it will *not* look good on someone else's computer and that the HTML codes will leak out in the message text. This is because NetLogo splits your message in multiple `JLabel` objects (https://github.com/NetLogo/NetLogo/blob/5.x/src/main/org/nlogo/swing/UserDialog.java) and that each `JLabel` must have complete, HTML code independent from the other ones. Even if you achieve this on your machine, you have no guarantee that the split will be the same on another machine. It varies from OS to OS (in rare cases, it can also vary with the user's JVM font settings).

## Action keys

Refrain from assigning such action keys to buttons unless the model will significantly benefit. Most of the time action keys are visual clutter.

Games, HubNet clients, and solo versions of HubNet activities are all good examples of where action keys are important.

## World wrapping

Think about whether world wrapping should be on or off (horizontally and/or vertically). Is the phenomenon modelled logically a torus, a box, or a cylinder? Keep in mind that turning wrapping off means that the edges become special cases that may need to be dealt with in the code.

## Color blindness awareness

According to [Wikipedia](https://en.wikipedia.org/wiki/Color_blindness#Background):

> Color blindness affects a large number of individuals, with protanopia and deuteranopia being the most common types. In individuals with Northern European ancestry, as many as 8 percent of men and 0.4 percent of women experience congenital color deficiency.

That's a lot of potential NetLogo users!

Ideally, all of our models would be easily usable by people affected by various forms of color blindness. A lot of models in the library currently fall short of that standard. We should aim to do better for new models.

Here a few tips that can help:

- Don't rely solely on color to convey meaning. Shape is the most obvious alternative, but size and sometimes labels can also be used. Texture is also a good tool but can be hard to use in NetLogo.

- Ask a color blind person to test your model! Alternatively, you can use a software tool to simulate the effect of color blindness on your screen. I like http://colororacle.org/: it's open source and works on Mac, Windows, and Linux. This [StackOverflow question](http://stackoverflow.com/questions/1520491/how-to-test-gui-for-color-blind-person) has links to many other tools.

- Use a "color blind safe" color palette. http://colorbrewer2.org/ has a few and some of those are available in the [Palette extension](https://github.com/NetLogo/Palette-Extension) that is bundled with NetLogo.

- [Read about it!](https://www.google.ca/search?q=designing+for+colour+blindness)

# Info tab

## First paragraph

The first paragraph only of WHAT IS IT? is what will show up in the Models Library dialog when the model is selected. So the first paragraph should be able to stand on its own as a brief and self-contained description of the model. "Brief" means 500 characters or less.
Any more detailed explanation of what the model is about can go in subsequent paragraphs of WHAT IS IT?. Explanation of the rules behind the model should go in HOW IT WORKS, not WHAT IS IT?.

## Don't say "graphics window"

It isn't called that, it's called the view. Usually it's not necessary to specify 2D view or 3D view, but in some contexts specifying may be appropriate. Also don't say "screen", again, view is more appropriate.

Check the Procedures tab for this as well — a comment there might refer to the graphics window.

## Avoid NetLogo jargon

Make sure the text, including How it Works, except for the "NetLogo Features" section, does not assume familiarity with NetLogo programming. For example, it shouldn't refer to "turtles" when it could just say rabbits or molecules or people or what have you. Similarly for "patches", "observer", and other NetLogo jargon. (This isn't a necessarily a hard-and-fast, 100%-of-the-time rule... use your judgment.)

## Model name

Don't put the model name at the top.

## Non-ASCII characters

Non-ASCII characters are now OK in NetLogo 5.0, and since you should be using 5.0, go ahead and add them if needed. This section used to explain that they were bad. This is no longer the case.

## Line breaks

Remove manual line breaks from info tabs. NetLogo will do its own line-wrapping based on the width of the window.

## Fixed width font

If there are any parts of the info tab that must be in a fixed width font to line up correctly, this is most easily achievable by indenting each line by four spaces. Example:
 
                        1%         +    -
        H-A  + H O  <========>  H O  + A
                2                3

## Spelling and grammar

Proofread the info text for spelling and grammar. (At a minimum, you should paste the text into a word processor or text editor and use its spell check feature.)

## Default slider settings

Make sure the default slider settings are sensible (and match what is described in the info tab, if slider settings are discussed there).

Be careful — it's easy to accidentally change slider settings when you are fooling with the model. 

Don't inadvertently save changes you didn't want saved.

## Trailing blank lines

Remove any extra blank lines from the end.

## Spacing & formatting

Put two blank lines between sections. There should never be two consecutive blank lines within a section.

Put one blank line between paragraphs within a section.

In THINGS TO NOTICE, THINGS TO TRY, and EXTENDING THE MODEL, each suggestion should be its own paragraph. There's no need to put numbers or bullets in front of each suggestion.

## Required sections

Be sure that each of the following sections are found in the Info tab with the following formatting. There should be no section headers other than these, except in unusual cases.

It is never acceptable to omit a section.

In the past it has sometimes been the practice to have subheadings (within a section) in all capital letters, however, these should be changed to have lowercase letters, otherwise when converted to HTML the extra headers will look funny because they'll look like major headings instead of subheadings.

```
## WHAT IS IT?

(a general understanding of what the model is trying to show or explain)

## HOW IT WORKS

(what rules the agents use to create the overall behavior of the model)

## HOW TO USE IT

(how to use the model, including a description of each of the items in the Interface tab)

## THINGS TO NOTICE

(suggested things for the user to notice while running the model)

## THINGS TO TRY

(suggested things for the user to try to do (move sliders, switches, etc.) with the model)

## EXTENDING THE MODEL

(suggested things to add or change in the Code tab to make the model more complicated, detailed, accurate, etc.)

## NETLOGO FEATURES

(interesting or unusual features of NetLogo that the model uses, particularly in the Code tab; or where workarounds were needed for missing features)

## RELATED MODELS

(models in the NetLogo Models Library and elsewhere which are of related interest)

## CREDITS AND REFERENCES

(a reference to the model's URL on the web if it has one, as well as any other necessary credits, citations, and links)
```

# Content of sections

HOW IT WORKS is about how the model works abstractly, not about how the actual concrete code works. It should explain the rules of the model without referring to programming concepts or the contents of the procedures tab.

If the Interface tab is especially complicated, the HOW TO USE IT section could get quite long. If a lot of the stuff in the Interface tab is optional or obscure, you might want to postpone describing that stuff until THINGS TO TRY, in order not to break the overall readability and flow of the info tab. (If you do this, do put a sentence in HOW TO USE IT saying "Some additional options are described below under THINGS TO TRY.")

The distinction between THINGS TO NOTICE and THINGS TO TRY isn't always obvious. Usually THINGS TO NOTICE are things you can easily notice on the default settings (or with only easy, minor settings changes). THINGS TO NOTICE gets you hooked, THINGS TO TRY involves digging deeper.
Nothing in THINGS TO NOTICE or THINGS TO TRY should require any programming. Those kinds of suggestions go in EXTENDING THE MODEL.

## Credits and references

If the model is based on published sources (or web sites), it's good to include reference (or URL) information here. We have not enforced a specific reference style so far, but most models use something close to the [APA style](http://nuwrite.northwestern.edu/communities/social-sciences/apa-documentation.html).

It's OK for this section to be empty.

## Other things to keep in mind

Avoid using temporal marker that get outdated: in 2015, I corrected a bunch of models referring to "a recent Atlantic article" from... 2002. Don't underestimate the potential longevity of your model!

# Plotting

Use 5.0 plotting style! http://ccl.northwestern.edu/netlogo/5.0/docs/interface.html#plots
and if you need to update your model from 4.x style to 5.0 style, look here: 
http://ccl.northwestern.edu/netlogo/5.0/docs/transition.html#v50 

## temporary plot pens

Replace all uses of temporary plot pens (plot pens created by create-temporary-plot-pen) with permanent plot pens (plot pens that are defined in the plot edit dialog) unless you are certain they are necessary (in 99% of models, they are not). Usually this is only a problem with really old models (such as models converted from StarLogoT).

Cases where they are useful include when you want to create a number of pens that varies according to some parameter of the simulation. In the Hotelling's Law model, for example, we dynamically create one pen per store.

## `setup-plot`

If you have a `setup-plot` procedure in the Code tab you should instead set the appropriate values in the Plot edit dialog. Code that would previously gone into this procedure can now go directly into the Plot dialog, in the Plot Setup Commands and Pen Setup Commands fields.

In NetLogo 4.x, a `setup-plot` procedure was not necessary in 90%+ of models. For those that it was necessary, it was usually code such as setting the x or y range to some dynamic value (such as the number of turtles). In NetLogo 5.x this is unnecessary. If you find that you still think it is necessary to have a `setup-plot` procedure, you are probably doing something too complex and should consider asking for advice.

## Plot the initial state!

If you are using ticks, you are probably calling `reset-ticks` at the end of your `setup` procedure. `reset-ticks` calls `setup-plots` and `update-plots`, and so you will automatically be plotting the initial state. However, if you are not using ticks, and are calling `setup-plots` and `update-plots`, then the rest of this section must be read and handled correctly. 

The following bug is common, in fact nearly ubiquitous, in StarLogoT, NetLogo 4.x models and 5.0 models that don't use ticks. Please check for it. Many models use the following pattern to do plotting:
```
to setup 
  ...
  setup-plots
end

to go
  ...
  do-plots
end
```

The bug is that the initial state of the system is never plotted! What should be the first point in your plots, never gets drawn. Check for this bug, and if you see it, fix it by adding a call to `update-plots` at the end of `setup`.

# BehaviorSpace

Remember to check any included BehaviorSpace experiments. If you change the names of anything, old experiments might not run anymore.

# Copyright & citation info

The HOW TO CITE and COPYRIGHT AND LICENSE used to _not_ be included in models stored in the GitHub repository. As of June 2015, they are (see https://github.com/NetLogo/models/pull/67 for details).

Coded information about how to generate these sections is now stored as an HTML comment at the very end of the info tab. E.g.:

    <!-- 2008 NIELS Cite: Sengupta, P. -->

We call this the "legal snippet". You shouldn't have to touch it yourself.

What it means for you:

- If HOW TO CITE and COPYRIGHT AND LICENSE sections are already there, don't touch them. If you make any accidental changes, an automated test will complain when your model is pushed back to the repo. (No big deal. We'll just roll back the changes.)

- If it _needs_ to be changed, tell Arthur or Nicolas about it. We'll take care of modifying the legal snippet and/or the generation script.

- If it's a new model, don't put anything there. We'll take care of it.