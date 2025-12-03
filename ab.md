<img alt="ab spinning" src="images/ab_idle.gif"></img>

# Overview

AB is a set of tools that make building in CasualOS simple and user-friendly.
AB manifests itself as a spinning cube that can be interacted with. It's designed to be usable across a wide spectrum of device types including desktops, phones, tablets, and AR/VR headsets. Due to ab's device-agnostic focus, using ab is intentionally designed to be very simple: clicks/taps, as well as drags and drops. Beyond the physical interactions, ab will manifest its context-sensitive options in menus using the CasualOS menuPortal.

This document is intended to provide some context for the pieces that make up ab as well as how you can utilize the many tools it provides and extend it.

<a id="toc"></a>

- [Overview](#overview)
- [Skills](#skills)
  - [Shell](#shell)
    - [Commands](#commands)
      - [Add your own commands](#add-your-own-commands)

# Skills

Skills are the components that ab loads to extend its capabilities.

## Shell

### Commands

> [!TIP]
> `.help` in the chat bar shows available commands.

#### Add your own commands

AB Commands system is extensible, allowing users to add their own commands.

1. Listen for `@onABCommandsManagerCreated`
2. `@onABCommandsManagerCreated` will be passed an instance of `ABCommandsManager`

```typescript
// at the top of your `@onABCommandsManagerCreated` tag:
const abCommandsManager: ABCommandsManager = that;
```

3. Add your own commands like so:

```typescript
const abCommandsManager: ABCommandsManager = that;

abCommandsManager.addCommand('myCoolCommand', (args) => {
    // This is your callback function that executes when your command is used.
    // ...
    // ...
}, {
    shortDescription: 'This is a short description for the command.',
    longDescription: `This is an OPTIONAL much longer description for the command that only shows up in the help page specific to this command.
    
    It supports line breaks which make doing some basic formatting a lot easier.
    
    =========
    Header 01
    =========
    
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Suspendisse varius, ligula vitae tincidunt lacinia, mauris libero convallis justo, et tincidunt libero nunc vehicula nisi.

    > Duis non gravida sem.

    =========
    Header 02
    =========

    Aenean porta efficitur mattis. Curabitur iaculis porta ullamcorper. Nunc sodales lectus et dolor tincidunt, eu vulputate elit tincidunt. In id dolor non tortor commodo suscipit.
    `,
    usage: [
        '.myCoolCommand',
        '.myCoolCommand -v 3 -d',
    ],
    args: [
        {
            identifier: '-v',
            description: 'This is the -v parameter and it takes a number.',
        },
        {
            identifier: '-d',
            description: 'This is the -d flag',
        },
    ]
});
```

> [!TIP]
> You can check out ab's built-in commands on the `ab.shell.input` bot in the `@onABCommandsManagerCreated` tag.

[↑ back to top](#toc)