# How to use:
simply [download `executer.exe`](https://raw.githubusercontent.com/EnbuyukamcaTR/macro/47e13ae093ab7c35c775b50d82e8ed409da9e4d1/executer.exe), and run it (requires internet connection)

it fetches the code from `source` and runs it. you wont need to redownload the tool and you'll receive updates automatically

the source code is obfuscated, altough the project could go open source someday

# Info
this place is getting deleted soon! the stuff here will be in [the wiki](https://github.com/EnbuyukamcaTR/macro/wiki) instead

("[...]" are placeholders)

made with python 3.4.4, currently developed only by [me](https://github.com/EnbuyukamcaTR)

the tool will run the event order top to bottom, repeating infinitely, with subroutines as alt event orders

at runtime, loop count determines how many times the event order has went back to the top, and definite count increases on every node ran and never resets

nodes are the items inside of the event order, they all have different functions

nodes related to the mouse will be added on either v1.2 or v1.3

  - `write:[text]` - writes text
  - `press:[button]` - presses a button
  - `wait:[number]` - waits for an amount of time
  - `jump:[number]` - jumps to a location in the event order (changes the index)
  - `move:[direction],[amount]` - moves the mouse towards a direction (WILL BE ADDED SOON)
  - `moveto:[x],[y]` - sets the mouses position (WILL BE ADDED SOON)
  - `click:[left/right/middle]` - clicks with the mouse (WILL BE ADDED SOON)
  - `scroll:[up/down]` - scrolls up or down (WILL BE ADDED SOON)
  - `subroutine:[name]` - subroutines are also listed as nodes under the event order

subroutines have their own event order, currently 3 arguments and 4 conditional settings

arguments:
  arguments (could also be referred to as parameters) are simply the subroutines settings
  - random use
  instead of running the subroutines event order top to bottom like the actual event order, it will make it so that one random node from the subroutines event order will be chosen and ran, and the rest skipped
  - conditionality
  allows the conditional settings to be enforced, otherwise they wont apply
  - asynchoronous execution
  the subroutine will attempt to run after every node ran from the main event order, it is reccomended to use this with the conditional settings

conditional settings:
  conditional settings only apply if conditionality is enabled for the subroutine
  - "Use Every"
    automatically enabling asynchronous execution for the subroutine, this conditional setting makes it run every [amount] of the [type] count
    
    [type] can be either loop count or definite count
    
    [amount] can be any number
  - "Cooldown"
    after the subroutine runs, the subroutine will go on cooldown and not run (and will be skipped on its turn) for [amount] turns
    this is very useful when paired with asynchronous execution
    
    [amount] can be any number
  - "Random"
    the subroutine will get a [amount] in 100 chance to run on its turn
    
    [amount] can be an integer or a floating point number
  - "Else"
    the subroutine will only run if [subroutine] has not run, could not run, or failed on the current loop of the event order
    
    `if subroutine has not ran then run subroutine` (pseudocode)
    
    [subroutine] can be any subroutine from the event order except for itself

note: subroutines do NOT have a subroutine node, nested subroutines arent possible for now

(this is more "forced" than just not made yet, as this would only work if everything was stored under one dictionary)

note 2: the reason jump node in a subroutine will still edit the main event orders index is because it would create an infinite loop unless it has conditionality

the tool itself has 3 settings (and one extra):

- Random waits

  increases the wait time between nodes by 0-2 seconds (float, random)
- Random duration increases for wait nodes

  increases the duration of wait nodes by 0-2 seconds (float, random)
- Traceback on errors

  gives Python's `traceback` on errors
  "`Traceback: (most recent calls last)`"

the other one is in the event order editor
- Expand subroutines

  nodes inside subroutines will be visible directly from the main branch, without the need of going into the subroutine editor


