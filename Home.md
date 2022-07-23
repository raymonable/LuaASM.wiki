### Wiki Notice

*This is going to be the only page in the wiki; no other pages are necessary.*

Instructions marked with a:
 - green dot, are safe to use in tpscript & LuaASM (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
 - yellow dot, are only usable in LuaASM (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))

### Instructions List
`call (function) (arguments)`
Calls a Lua / Luau function. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`callset (towrite) (function) (arguments)`
Calls a Lua / Luau function, and sets `(towrite)` to the return value. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`safecall (function) (arguments)`
Calls a Lua / Luau function, but wrapped in a pcall. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`safecallset (towrite) (function) (arguments)`
Calls a Lua / Luau function, and sets `(towrite)` to the return value, but wrapped in a pcall. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`setindex (object) (index) (value)`
Sets an index of an object. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`setfindex (object) (towrite) (index)`
Sets a variable to an index of an object. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`set (variable) (value)`
Sets a variable with a value. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`log (variable)`
Logs a variable to the console. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`logtxt (text)`
Logs text to the console. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`logtbl (table)`
Logs the contents of a table to the console. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`ls (string)`
Loadstring a script. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`opp (variable)`
Sets a boolean variable to the opposite of itself. *TPScript uses `not`, so it's considered incompatible.* (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`neg (variable)`
Sets a number variable to the negative of itself. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`len (towrite) (variable)`
Gets the length of a table or string. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`chk (towrite) (type) (variable_a) (variable_b)`
*Check*s / compares two variables. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))

```
Valid types and what they do:
'$equ' => (variable_a == variable_b)
'$grt' => (variable_a > variable_b)
'$lss' => (variable_a < variable_b)
'$elss' => (variable_a >= variable_b)
'$egrt' => (variable_a <= variable_b)
```
***
`cmt`
Doesn't do anything, used for comments. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`opr (variable) (type) (tooperate)`
Operates on a variable. *TPScript may support this eventually.* (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))

```
Valid types and what they do:
'$add' => (variable + tooperate)
'$sub' => (variable - tooperate)
'$mul' => (variable * tooperate)
'$div' => (variable / tooperate)
```
***
`hook (tohook) (path) (allowinteruptions / boolean)`
Hooks to an RBXScriptSignal to jump to a `jmp` label. (May be broken right now) (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`setfhook (writeable variable arguments)`
Sets the supplied writeable variable arguments to the return values of the hook. *Use only in a hooked jump.* (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`end`
Stops the script. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`jmp (label)`
Jumps to the specified `jmp` label. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`jmpif (variable) (label)`
Jumps to the specified `jmp` label if `(variable)` is true. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/GreenDotDownscaled.png?raw=true))
***
`ret`
Ends a `VF` with or without additional return values *likely functions differently in TPScript* (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`halt (number)`
Waits for `(number)` milliseconds. *`wait (number)` is the supplement for TPScript.* (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))
***
`tick`
Waits for the next Heartbeat. (![](https://github.com/raymonable/LuaASM/blob/main/wiki_assets/YellowDotDownscaled.png?raw=true))

### Deprecated Instructions

These are instructions that are only kept for support and have supplements that work better.

They may be removed with any commit


`add (variable) (number)`
Adds `(variable)` and `(number)` together. Replaced by `opr $add`.
***
`sub (variable) (number)`
Subtracts `(variable)` and `(number)`. Replaced by `opr $sub`.
***
`mul (variable) (number)`
Multiplies `(variable)` and `(number)` together. Replaced by `opr $mul`.
***
`div (variable) (number)`
Divides `(variable)` and `(number)` together. Replaced by `opr $div`.

### Jump Labels
Jump labels are used for `jmp` and `jmpif`.

They are defined by `::name` or `@name` (exclusively for LuaASM), and allow you to move to different points in your script.

### Virtual Functions
Virtual functions are essentially just the interpreter wrapped in a lua function.
They will still affect the primary environment (for now) and don't support arguments (for now).

`VF`s are unfinished, so use them cautiously, code may not function by the latest commit.

They are defined by `:-` (exclusively for LuaASM), and won't act similarly to `jmp` labels.
Also, they will be ignored by the interpreter; meaning they can be placed just about anywhere without issues.

Example:
```
:-test;
log test;
set _a 0;
ret _a; cmt you have to always end your functions with a ret. you can add additional return values here and use setfvfunc to retrieve em (for now);

call test; cmt eventually setfvfunc will be replaced by just a callset, but this'll have to do for now;
setfvfunc a;
log a; cmt prints 0;
```

### Additional Information (about LuaASM / TPScript)
TPScript will only run your script until it reaches the last instruction.

LuaASM doesn't stop, and instead just loops over a `wait` (only if there's at least one hook active.)