# Running the automated test suite
We'll add more details on how to set up `sbt` at a later date.

## Running the same suite of tests that runs on Jenkins (Build Server)
### Run NetLogo models
```sbt test```
### Run NetLogo 3D models
```sbt -Dorg.nlogo.is3d=true```

## Run All tests (only Locally)
As of [f9ab7c5](https://github.com/NetLogo/models/commit/f9ab7c566ac242f965f2f5a39fc7ed8bd9fa1261), this is accomplished similarly to how we run 3D models tests:

```
sbt -Dorg.nlogo.onLocal=true
sbt -Dorg.nlogo.onLocal=true -Dorg.nlogo.is3d=true
```

# Generating Stats about the Models Library

```sbt runMain org.nlogo.Stats```

This generates a [histogram of prim usage](https://github.com/NetLogo/models/blob/master/test/stats/usage_of_primitives.svg) across all Sample Models. We try to update the copy of this png in the repo on each major Models Library release.

![](https://github.com/NetLogo/models/blob/master/test/stats/usage_of_primitives.svg)

You can also generate a "text" histogram of model lengths by running [this Scala script](https://github.com/NetLogo/models/blob/master/bin/ModelLengths.scala):

```scala -nc bin/ModelLengths.scala```

This has to be manually updated, but here's the histogram as of `e35ce19`:

```
850-874 = * (1)
825-849 =  (0)
800-824 = * (1)
775-799 = ** (2)
750-774 =  (0)
725-749 =  (0)
700-724 =  (0)
675-699 = * (1)
650-674 =  (0)
625-649 = ** (2)
600-624 =  (0)
575-599 = * (1)
550-574 = * (1)
525-549 = ***** (5)
500-524 = * (1)
475-499 = ** (2)
450-474 =  (0)
425-449 = ** (2)
400-424 = ***** (5)
375-399 = **** (4)
350-374 = ****** (6)
325-349 = ********* (9)
300-324 = ***** (5)
275-299 = ******** (8)
250-274 = **************** (16)
225-249 = ******************** (20)
200-224 = **************** (16)
175-199 = ************************* (25)
150-174 = ********************* (21)
125-149 = ****************************** (30)
100-124 = ***************************************** (41)
 75- 99 = ******************************************************************** (68)
 50- 74 = *************************************************************************************************** (99)
 25- 49 = ************************************************************************************************************************************** (134)
  0- 24 = ********************************************************************************** (82)

```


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

# Compare behavior to other sources

Are there other implementations of the same or similar rules out there on the web? It might be worth checking this model against those, too.

Is there a book or paper that describes how the model is supposed to work and what the results are supposed to be? If so, checking it against that would be good. Theoretically, the author should be doing this process (Validation) but sometimes it's best to have a second check.

# Plotting

As of NetLogo 5.0, there's basically no reason for including plotting code inside the CODE tab. If you need to update a model from 4.x style to 5.0 style, look here: 
http://ccl.northwestern.edu/netlogo/5.0/docs/transition.html#v50 

## Temporary plot pens

Replace all uses of temporary plot pens (plot pens created by create-temporary-plot-pen) with permanent plot pens (plot pens that are defined in the plot edit dialog) unless you are certain they are necessary (in 99% of models, they are not). Usually this is only a problem with really old models (such as models converted from StarLogoT).

Cases where they are useful include when you want to create a number of pens that varies according to some parameter of the simulation. In the Hotelling's Law model, for example, we dynamically create one pen per store.

# Copyright & citation info

The HOW TO CITE and COPYRIGHT AND LICENSE used to _not_ be included in models stored in the GitHub repository. As of June 2015, they are (see https://github.com/NetLogo/models/pull/67 for details).

Coded information about how to generate these sections is now stored as an HTML comment at the very end of the info tab. E.g.:

    <!-- 2008 NIELS Cite: Sengupta, P. -->

We call this the "legal snippet". You shouldn't have to touch it yourself.

What it means for you:

- If HOW TO CITE and COPYRIGHT AND LICENSE sections are already there, don't touch them. If you make any accidental changes, an automated test will complain when your model is pushed back to the repo. (No big deal. We'll just roll back the changes.)

- If it _needs_ to be changed, tell the current Models Czar about it. We'll take care of modifying the legal snippet and/or the generation script.

- If it's a new model, don't put anything there. We'll take care of it.