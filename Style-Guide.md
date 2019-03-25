***

(Please also see the separate [Coding Guidelines](https://github.com/NetLogo/models/wiki/Coding-Guidelines) page.)

# File Naming Guidelines

## Capitalization & spacing

Correct: `My Amazing Model.nlogo`

Incorrect: `my amazing model.nlogo`, `My amazing model.nlogo`, `MyAmazingModel.nlogo`

As of NetLogo 6.1, the stuff before the `.nlogo` is considered the title of the model, so you want it to look clean and readable.

# Filename & punctuation

* Hyphens and apostrophes are OK. Slashes and colons are not.

##   Word order

* Name closely related models so they alphabetize together, even if makes the names read oddly. So for example: GasLab Gas in a Box, GasLab Free Gas, CA 1D Elementary, CA 1D Totalistic, etc.

## 3D

All 3D models should have "3D" (and not "3-D") at the end of the name.

# INTERFACE tab

## Layout

Vertically, settings that only affect SETUP should come first, followed by SETUP and GO, followed by settings that are OK to change while the model is running. The idea is to put the controls in the same order the user will use them.

Try to lay things out in such a way that if the user wants to make the world and/or view bigger, they won't have to rearrange a bunch of stuff. This usually means avoiding putting stuff to the right or bottom of the view. (Not a hard and fast rule.)

## Snap to grid

NetLogo includes a "snap to grid" feature, under the Edit menu. Use this when creating or moving GUI widgets. This makes it easier to ensure that widgets are of the same size, or that they're aligned. The settings is saved with the model.

Keep in mind, however, that ["snap to grid" doesn't work when zoomed in](https://github.com/NetLogo/NetLogo/issues/296), so you may want to press <kbd>Ctrl</kbd><kbd>0</kbd> before moving widgets around.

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

## World wrapping

Think about whether world wrapping should be on or off (horizontally and/or vertically). Is the phenomenon modelled logically a torus, a box, or a cylinder? Keep in mind that turning wrapping off means that the edges become special cases that may need to be dealt with in the code.

## Position of 2D view

Put the 2D view on the top right, so it can easily be made larger without covering other widgets. It's best not to put anything to the right or below the view (although for some models with very crowded interfaces sometimes we throw up our hands and do it anyway). If you must, you can put some interface items above the view, but this is unorthodox and shouldn't be done unless you really feel you need to.

When deciding on the overall window size, it's best if everything can fit on a 1024x768 display. Remember to leave some room for taskbar, dock, menubar, etc. If fitting comfortably within 1024x768 is impossible, then you should consider what will happen when the interface tab becomes scrollable and position widgets appropriately.

## View not used?

If the model doesn't use the view, it's OK to make the view very short by setting screen-edge-y to 0, but don't try to make it super narrow by setting screen-edge-x to something tiny. It's better to let the 2D view have a reasonably normal width so there's room for the tick counter and so on. In the applet, the speed slider is in the gray strip at the top of the view, so that's another reason not to make it very narrow.

## Patch size

Make the patch size a round number (e.g. 10.0 not 10.7). This can make the 2D view look a little nicer.

## Turtle shapes

All shapes need names. There's no need to end shape names in "-shape", like "circle-shape"; just say "circle".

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

## Slider units

Use the "units" slot in sliders if appropriate to indicate what units the slider is in.

## Default slider settings

Make sure the default slider settings are sensible (and match what is described in the info tab, if slider settings are discussed there).

## All slider combinations work

Many models have setup procedures that take values from several sliders. In the past, modelers have written procedures that cause run-time errors for certain combinations of the slider values. The modelers missed these combinations, because there were so many possible combinations. If you are concerned that your model could have such a problem, one way to go about it is to run the model through BehaviorSpace, making sure that all the slider combinations are covered.

## Monitors

Set the number of decimal places in monitors appropriately. (The default is 3, but in many cases 1 or 2 would be more appropriate.)

## Action keys

Refrain from assigning such action keys to buttons unless the model will significantly benefit. Most of the time action keys are visual clutter.

Games, HubNet clients, and solo versions of HubNet activities are all good examples of where action keys are important.

## Stopping the go button

Does the model have a natural stopping point, for example, when all the turtles are dead? If so, the "go" button should "unpress" itself if the model reaches that point, using the `stop` command.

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

BehaviorSpace also expects this "stop check" to be at the top of the `go` procedure to be if you want to still have the final state of the model included in the results.

Not all models have natural stopping conditions (such as all the turtles being dead) — many models just run forever and therefore have no need for added code like this.

## Plotting

In general, you should not use plotting code INSIDE the CODE tab. Instead, refer to the "5.0 Plotting" Style Guide and use the Plot Editor to manipulate your plots: http://ccl.northwestern.edu/netlogo/5.0/docs/interface.html#plots 

In addition, plots should have readable titles (main and axes) and should generally include units. Try not to display _too much_ information in a single plot. Remember, you can always add an additional plot.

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

# Code Stuff

## HubNet Setup

`hubnet-reset` should only be called in `startup` not in `setup`. `setup` should not destroy any information needed to communicate with clients. If the teacher needs to kick out all the client s/he can use the RESET-INTERFACE button in the Control Center which you may want to point out in the info tab.

## Communicating with the user

If the model needs to tell the user that something has gone wrong, use `user-message`. If you use show or print, the user might not see it because they might have hidden the command center.

If the model wants to print messages from time to time as it runs, it should use `output-print` (and/or the other `output-` commands). Add an Output area to the interface for the output to show up in. Doing so has several advantages:

* The output will be visible even if the user has hidden the command center.

* You can give the output a fairly narrow area of the screen if you want, whereas the command center is always the full width of the window.

### Avoid HTML in `user-message` dialogs

It may look good on your own computer, but there is a very high chance that it will *not* look good on someone else's computer and that the HTML codes will leak out in the message text. This is because NetLogo splits your message in multiple `JLabel` objects (https://github.com/NetLogo/NetLogo/blob/5.x/src/main/org/nlogo/swing/UserDialog.java) and that each `JLabel` must have complete, HTML code independent from the other ones. Even if you achieve this on your machine, you have no guarantee that the split will be the same on another machine. It varies from OS to OS (in rare cases, it can also vary with the user's JVM font settings).

# INFO tab

## Required sections

Be sure that each of the following sections are found in the INFO tab with the following formatting. There should be no section headers other than these, except in unusual cases.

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

## First paragraph

The first paragraph of the WHAT IS IT? section should be able to stand on its own as a brief and self-contained description of the model. "Brief" means 500 characters or less. This is because if your model was put in the Models Library, the first paragraph of WHAT IS IT? is what will show up in the Models Library dialog when the model is selected.

The more detailed explanation of what the model is about can go in subsequent paragraphs of WHAT IS IT?. Explanation of the rules behind the model should go in HOW IT WORKS, not WHAT IS IT?.

## Don't say "graphics window"

It isn't called that, it's called the view. Usually it's not necessary to specify 2D view or 3D view, but in some contexts specifying may be appropriate. Also don't say "screen", again, view is more appropriate.

## Avoid NetLogo jargon

Make sure the text, including HOW IT WORKS (and excepting the "NETLOGO FEATURES" section) does not assume familiarity with NetLogo programming. For example, it shouldn't refer to "turtles" when it could just say rabbits or molecules or people or what have you. Similarly for "patches", "observer", and other NetLogo jargon.

## Line breaks

Remove manual line breaks from info tabs. NetLogo will do its own line-wrapping based on the width of the window.

## Fixed width font

If there are any parts of the info tab that must be in a fixed width font to line up correctly, this is most easily achievable by indenting each line by four spaces. Example:
 
                        1%         +    -
        H-A  + H O  <========>  H O  + A
                2                3

Be careful — it's easy to accidentally change slider settings when you are fooling with the model. 

Don't inadvertently save changes you didn't want saved.

## Trailing blank lines

Remove any extra blank lines from the end.

## Spacing & formatting

Put two blank lines between sections. There should never be two consecutive blank lines within a section.

Put one blank line between paragraphs within a section.

In THINGS TO NOTICE, THINGS TO TRY, and EXTENDING THE MODEL, each suggestion should be its own paragraph. There's no need to put numbers or bullets in front of each suggestion.

## Credits and references

If the model is based on published sources (or web sites), it's good to include reference (or URL) information here. We have not enforced a specific reference style so far, but most models use something close to the [APA style](http://nuwrite.northwestern.edu/communities/social-sciences/apa-documentation.html).

Even if you haven't used outside sources, we ask that you please add the following citation for the NetLogo software itself

    Wilensky, U. (1999). NetLogo. http://ccl.northwestern.edu/netlogo/. Center for Connected Learning and Computer-Based Modeling, Northwestern University, Evanston, IL.

NetLogo is an academic academic project and as such, citations of the software itself are a main way of how its impact is measured.

## Other things to keep in mind

Avoid using temporal markers that get outdated: "a ~recent~ Atlantic article" Don't underestimate the potential longevity of your model!

# BehaviorSpace

Remember to verify any included BehaviorSpace experiments. If you change the names of anything, old experiments might not run anymore.