Livecoding has been enabled by default in shoebot, enable it from the 'Livecoding' menu in GEdit


## Where is the code
The 'Executor' lives in livecode.py

## IDE <--> Shoebot comms

Shoebot has a commandline shell, the editor starts shoebot in this mode.

When code is edited, the IDE enters ```load_base64 %code``` into the shell.


## Livecoding lifecycle

Code can be 'known_good' or 'tenuous'.   This is managed by the LiveExecution class.


### Known Good code

If an exception occurs, then it will be thrown as normal.

When shoebot starts, code is assumed 'known_good'.


### Tenuous code

Edited code is received, and is assumed tenuous.

A snapshot of the current namespace is taken.

The tenuous code is executed

If no exceptions occur then it is promoted to 'known_good'.

If exceptions occur then the namespace is reverted and the tenuous code discarded.



# In Detail

Shoebot is started with -l to activate the shell.

For debugging purposes you can open this too
```sbot -w examples/animation/hynoval.bot -l```

```
Experimental Feature - for ide integration.
(bot) help

Documented commands (type help <topic>):
========================================
help  load_base64  restart  rewind  speed  title

Undocumented commands:
======================
EOF  bye  exit  quit

(bot) 
```

## What breaks

Probably a lot of things !

* super, you can get round this by using
```super(self.__class__, self)...``` instead of using the normal syntax.

* Non 'dynamic' scripts - (scripts without a 'draw')
These cause issues with the GUI anyway (bug #1) + a different graphics pipeline could help.

## TODO
In the future, we can either fix these issues, or switch to a project like 'pyhotreload' which fixes some issues, but does need a couple of things adding to support the shoebot style of livecoding.