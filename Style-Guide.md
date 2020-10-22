Nearly every major programming language has its own style guide: a set of conventions about how one should write code. The more consistent the style, the more readable a project tends to be. 

NetLogo model development is no exception to this rule. The NetLogo style guide is meant to serve as a reference document for NetLogo developers and model makers to showcase our chosen model-authoring style. While community members shouldn't perceive the document as completely immutable, we do use the guide as the definitive way of authoring and reviewing models featured in the [NetLogo Models Library](github.com/NetLogo/models).

The guide addresses all aspects of a model including details on file naming, the [INTERFACE tab](https://github.com/NetLogo/models/wiki/The-INTERFACE-Tab), the [INFO tab](https://github.com/NetLogo/models/wiki/The-INFO-Tab), and the [CODE tab](https://github.com/NetLogo/models/wiki/The-CODE-Tab).

For the Models Library, we use an even stricter holistic standard:
- The CODE should be readable (e.g. well structured and well written) and close-to-understandable by a person who is becoming familiar with NetLogo. 
- The INFO tab should succinctly and accurately describe the phenomenon being modeled. A reader who does not have any background in the subject should be able to at least garner some understanding of what is going on. 
- The INTERFACE should be intuitive and it should be possible to use the model (at least tinker with it) without having to refer to the Info tab immediately.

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