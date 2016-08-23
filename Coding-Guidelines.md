Note: Those are the coding guidelines that we (loosely) try to apply to new or revised models in the NetLogo Models Library. They are intended for internal CCL use (and, as such, written in a somewhat informal style) but may hopefully be useful to general NetLogo users.

***

(Please also see the separate [[Style Guide]].)

NetLogo code (and HubNet activities) has multiple purposes. The code must be functional, but it should also be readable to someone who wants to know what the exact rules of the model are. Every model should also be a good code example since people use our models to learn how to program and base their own models off them. Ideally, all of the code in every model in the Models Library should be technically, stylistically, and visually exemplary, because looking at our models is one of the main ways that NetLogo users learn how to code and learn what good code looks like.

Below are a lot of specific dos and don'ts for NetLogo code, but it's not an exhaustive list. When you're checking out a model, please do your best to make sure that the code (including comments) is the best possible code that you can make it.

# Comments

Make sure code is adequately commented. Don't assume that users are expert programmers. It's particularly important to comment anything unusual, tricky, or obscure in the code -- much less important to comment every local variable or every line of code.

Every global variable and every turtle or patch variable should have a short comment (usually just one line) saying what it is for; the comment should give some indication of whether the variable holds a number or a string or an agentset or what. (Note that saying e.g. "how many" is sufficient to convey that it's a number.)

## Don't leave commented-out code lying around

We already have GitHub to track the history of our models. If a line is not needed anymore, just delete it.

## Don't sign your comments

Programmers sometime sign comments with their initials and a date. Don't do that in the Library.

## One or two semicolons?

NetLogo syntax only requires one semicolon (`;`) to introduce comments, but most models in the library use two (`;;`). I _think_ that the source of double semicolons is [an old LISP convention](http://www.gnu.org/software/emacs/manual/html_node/elisp/Comment-Tips.html). 

But since double semicolons serve no real purpose in NetLogo, new models should just use one.

For existing models, consistency is the most important criteria: if you're editing an existing model with double semicolons, keep using that. Or convert the whole model to single semicolon. Just don't mix the two in the same model.

## Identify turtle and patch procedures

Any turtle or patch procedure should be commented as follows:

```
to move ; turtle procedure
  forward 1
end
```

If it's an observer procedure, it's not necessary to say so explicitly:

```
to go
  ask turtles [ move ]
end
```

# Variable Naming

Name variables like this: `leopard-spot-count`, and not like `leopardspotcount` or `leopardSpotCount` or `leopard_spot_count`.

We allow use of capital letters if it is accepted abbreviations. For instance, in Climate Change, Infrared Rays and carbon dioxide are abbreviated respectively `IRs`, and `CO2s`. So if it is an accepted abbreviation, it's fine. If it's not, don't use capital letters.

## Naming of booleans

Every Boolean (true/false) variable and reporter (and switch) should have a name ending in a question mark, like this: `grow-grass?`.

## Breed names

Breed declarations should ALWAYS have both a plural form and a singular form. If there is not a clear singular form of the breed name, prefix it with "`a-`". Never omit the singular entirely.

```
breed [ wolves wolf ]
breed [ sheep a-sheep ]
```

# Procedure order

Put the procedures in a logical order: `setup`, then `go`, then supporting procedures, then plotting procedures at the end (but you probably shouldn't have plotting procedures in your code).

Big headers intended to group procedures together (like `;;;;; SETUP PROCEDURES ;;;;;`), while fairly common in the library, don't add much to readability and should be avoided.

# Abbreviations

These are the only OK abbreviations: `fd`, `bk`, `lt`, `rt`. And even then, you should probably use the full version (i.e., `forward`, `back`, `left` and `right`).

Don't abbreviate: `ca`, `cro`, `crt`, `pu`, `pd`, `ppu`, `ppd`, `bf`, `bl`, `cd`, `cp`, `ct`, `ht`, `st`, `se`.

The idea is that for readability, we should only use a few of the most common abbreviations. In their own code, users are free to save themselves typing using abbreviations if they want, but in sample code, we should favor readability.

# Some primitives are best avoided...

## `ask-concurrent`

In [the documentation of `ask-concurrent`](http://ccl.northwestern.edu/netlogo/docs/dictionary.html#ask-concurrent), it says:

> This primitive exists only for backwards compatibility. We don't recommend using it new models.

...and we don't want new models in the Library to use it!

## `who`

While there _are_ some legitimate uses for `who` numbers, those are few and far between. If you're thinking of using `who` numbers for something, think again: there is most probably a better way.

## `no-display`

As [Seth says](https://github.com/NetLogo/models/pull/131#issuecomment-142043687):

> 99%, if not 100%, of uses in the past were to compensate for the nonexistence of tick-based updates in older NetLogo versions, or were just because people didn't understand they should be using tick-based updates instead.

# Formatting

The code should be as easy to read as possible. Look at other models to see what easy to read code looks like. We haven't really arrived at a uniform style for where to put line breaks and spaces, etc., but whatever style you choose, apply it consistently. Use 2 spaces to indent each level of code.

That being said, do try to apply the following guidelines:

## Avoid long lines

I haven't yet started enforcing it systematically, but I'm thinking of adopting an 85 chars per line limit for library models (https://github.com/NetLogo/models/issues/111). Why 85? Because that was the limit for the IABM textbook and the library should be consistent. Having shorter lines has lots of advantages anyway:

  - It encourages good practices like breaking up a long expression into a few local variables and/or reporters.
  - It makes it easier to quote a piece of code in a blog post, a paper, or something like that.
  - It works better for people that have older screens with lower resolution.
  - You can zoom in the code (using <kbd>Ctrl</kbd>-<kbd>+</kbd>) and still see complete lines (very useful when teaching, amongst other things).
  - You can keep your NetLogo window small if you want to (I often work with NetLogo and other programs side by side).
  - It makes it easier to view side-by-side diffs on GitHub or in your local diff tool (something I use all the time).
  - It just generally reads better.

Do you want a good trick to make it easier to follow that rule? Use a ruler! Paste this into your code:

    ;-----------------------------------------------------------------------------------;

That's 85 characters long.

## Use only one command per line

Code like:

    set fly? false set run? false if breed = frogs [ set jump? true ]

reads much better as:

    set fly? false
    set run? false
    if breed = frogs [ set jump? true ]

## Use one blank line between procedures

No more, no less. One is enough.

## Remove trailing blank lines

Remove any extra blank lines from the end.

## Don't overdo it with the parentheses

They can be useful to clarify the order of operations when it is not immediately obvious but can be omitted most of the time.

In particular, avoid `if (condition?) [ ... ]`; it's just noise.

## Put a zero in front of fractional numbers

Use `0.2` instead of `.2`. The leading dot, by itself, is just too easy to miss.

## Put spaces inside square brackets

E.g.:

    print [ size ] of turtles

## Don't put spaces inside parentheses

E.g.:

    print (size + 2) * 3

# Coding Style

## Avoid globals!

Global variables are an endless source of errors and they make a model much harder to understand. They should only be used as a last resort. Avoid them like the plague if you can!

In a nutshell: the main problem with global variables is that they can be modified from anywhere in your program (including plot or widget code) so it's hard to reason about the values that they can possibly hold at any particular time. Here is a more detailed explanation if you are interested: [Why you should probably avoid global variables in NetLogo](https://gist.github.com/nicolaspayette/8051fa9c289897c4bf97c4d6abf3386d).

Their use can often be avoided by passing parameters around.

### Don't use globals as constants

It is sometimes tempting to use globals to compensate for the lack of constants in the NetLogo language. If, for example, you wanted to use [tau](http://tauday.com/tau-manifesto) instead of pi, you could do:

    globals [ tau ]

    to setup
      clear-all
      set tau pi * 2
    end

But this has two problems:

- You have no formal guarantee that the value always stays the same (you could, for example, have a forgotten, less precise, `set tau 6.2831853` lying around somewhere in the code).

- Until `setup` is called, the value of your uninitialized `tau` variable is `0`, meaning that any code using `tau` will give wrong results.

Don't hesitate to use reporters instead of globals to simulate constants:

    to-report tau
      report pi * 2
    end

This ensures that the value of `tau` will _always_ be the same. And don't worry about the use of a reporter making your code slower until it becomes a demonstrable problem (which will probably never happen).

## Don't forget that boolean values can be used directly

It's not uncommon to see code like:

    ifelse any? out-link-neighbors
      [ set has-neighbors? true ]
      [ set has-neighbors? false ]

This can be replaced by:

    set has-neighbors? any? out-link-neighbors

## Avoid `= true` or `= false`

Writing `if condition? = true` is unnecessary. It can be replaced by `if condition?`.

Similarly, `if condition? = false` can be replaced by `if not condition?`.

The only exception to that rule is when checking the value of a global variable that could possibly still have its "uninitialized" value of `0`. But you should probably try to avoid that situation anyway.

## Don't leave `print`, `show`, `type`, and `write` statements in the code

If those were used for debugging, they should not be in the final version of the model.

If you want to communicate with the user, use an output widget and `output-print`, `output-show`, `output-type` or `output-write` instead.

## I general, don't leave development-related stuff in the code

For example, if you've used the [`profiler` extension](http://ccl.northwestern.edu/netlogo/docs/profiler.html) (always a good idea!), don't leave the profiling code in your model.

## Be turtle-centric!

For example,rewrite `set heading heading + 10` as `right 10`.

But also use your judgement. For example, `set heading random 360` is better than `right random 360`, since it is obvious that the resulting angle is not affected by the turtle's current heading.

## Don't use `count` when you could use `any?`

Don't use `if count turtles > 0` (or `>= 1`) when you could use `if any? turtles`. And don't use `if count turtles = 0` when you could use `if not any? turtles`.

## Learn to use `all?`

The `all?` primitive is useful to avoid double negations. Prefer `all? turtles [ condition? ]` to `not any? turtles with [ not condition? ]`.

## Initialize your variables

NetLogo initializes all variables to `0`. That's fine for numeric variables, but variable of other types should be initialized to a value that makes sense, e.g.: `false` for a boolean, `""` for a string, `[]` for a list, `no-turtles` for an agentset, `nobody` for an agent reference, etc. Even if it doesn't make a difference when your model runs, it could make one for somebody who is trying to analyse your model from the Command Center or from BehaviorSpace. For example, in the Flocking models, an expression like `mean [ count flockmates ] of turtles` would fail right after `setup` if `flockmates` was not initialized to `no-turtles`.

## When appropriate, prefer `set-default-shape` to `set shape`

The nice thing about `set-default-shape` is that if you create turtles from, e.g., the command center, they automatically get the right shape.