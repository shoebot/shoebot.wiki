The cmdline_reload branch implements experimental livecoding support.


## How it works

The IDE (Gedit usually) starts shoebot with the -l or --shell parameter - this starts shoebot with a shell so the IDE can send it commands.

When the text is edited, the IDE sends

```load_base64 code```

Where code is the current source code base64 encoded.


You can try the shell, by running shoebot with -l

```sbot -w examples\animation\Hypnoval.py -l```

Enter ```help``` to see the commands, it's mostly useful for IDEs, not humans at the moment.



## Handling errors

If the code edited code contains errors, then the shoebot will try and rollback to the last known good state and code.



## What breaks

Probably a lot of things !  - At the moment, it can break 'super', you can get round this by using
```super(self.__class__, self)...``` instead of using the normal syntax.

This will be fixed before the branch is integrated.



