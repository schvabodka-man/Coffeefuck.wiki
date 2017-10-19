Pretty simple

# Init
* First of all you make connection to it - server is listening on _/debuginp_ and outputs on _/debugout_
* Then you init debugger by sending program and input params(for sending input params more detailed - see [Rest api page](https://github.com/schvabodka-man/Coffeefuck/wiki/Rest-API) in wiki) to debugger. Send this stuff on _/coffeedebugger/debuginp_ (everything in json obliviously) with "command" param as "init", "app" param as your brainfuck code, and "args" param as your input.
* Use it!

# Running
* To make a step forward send "command" parameter as "next" to _/coffeedebugger/debuginp_
* To make a step backward send "command" param as "prev" to _/coffeedebugger/debuginp_