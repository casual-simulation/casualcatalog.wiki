<a id="top"></a>

<img alt="ab spinning" src="images/ab_idle.gif"></img>

# Overview

AB is a set of tools that make building in CasualOS simple and user-friendly.
AB manifests itself as a spinning cube that can be interacted with. It's designed to be usable across a wide spectrum of device types including desktops, phones, tablets, and AR/VR headsets. Due to ab's device-agnostic focus, using ab is intentionally designed to be very simple: clicks/taps, as well as drags and drops. Beyond the physical interactions, ab will manifest its context-sensitive options in menus using the CasualOS menuPortal.

This document is intended to provide some context for the pieces that make up ab as well as how you can utilize the many tools it provides and extend it.

> [!NOTE]
> Sections marked with :construction: are still being worked on.

- [Overview](#overview)
- [:construction: abConfig](#construction-abconfig)
- [abCore](#abcore)
- [skills](#skills)
  - [abShell](#abshell)
    - [:construction: artifact](#construction-artifact)
    - [:construction: create](#construction-create)
    - [:construction: grid](#construction-grid)
    - [:construction: input](#construction-input)
    - [:construction: search](#construction-search)
    - [:construction: store](#construction-store)
    - [:construction: utils](#construction-utils)
    - [commands](#commands)
      - [add your own commands](#add-your-own-commands)
  - [:construction: abInterface](#construction-abinterface)
    - [nuggets](#nuggets)
      - [loading nuggets](#loading-nuggets)
      - [publishing nuggets](#publishing-nuggets)
  - [:construction: abAction](#construction-abaction)
  - [:construction: abPersonality](#construction-abpersonality)
    - [:construction: config](#construction-config)
    - [:construction: manifestation](#construction-manifestation)
    - [:construction: arm](#construction-arm)
  - [:construction: abChannel](#construction-abchannel)

# :construction: abConfig

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

# abCore

abCore acts as the core/root of ab. It's primary purpose is to initialize ab and contain the functionality for loading ab skills that extend the functionality of ab. abCore is also where the functionality of updating ab at runtime occurs.

abCore can be accessed with the helper variable `ab` which is available to any scripts in CasualOS once the shouts `@onABInitialized`, `@onABAdded`, or the whisper `@onEggHatch` has occured.

> [!TIP]
> `ab` is a direct reference to the abCore `learn` bot and is considered the top-level ab bot. You can reach most of the ab skills from here as well using the link tags store on the learn bot.
>
> ```javascript
> // Use abCore's search bot link to call onLookupABEggs on search.
> ab.links.search.onLookupABEggs({...})
> ```
>
> ```javascript
> // Get the current dimension that ab is in from the remember bot.
> const abDim = ab.links.remember.abActiveDimension;
> ```

# skills

Skills are the components that ab loads to extend its capabilities.

## abShell

### :construction: artifact

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: create

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: grid

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: input

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: search

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: store

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: utils

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### commands

AB Commands are built are terminal style commands that can be entered into the ab chat bar (<kbd>`</kbd> key).

> [!TIP]
> `.help` in the ab chat bar shows a full list of available commands.

#### add your own commands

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

[↑ back to top](#top)

## :construction: abInterface

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### nuggets

Nuggets allow the loading and publishing of code snippets while in the sheet, tag, or system portal. It utilizes the codeButton form to offer several options to users while scripting in a tag.

To load a nugget, you can put the name of a nugget (no spaces) inside a set of brackets. Adding a period and v with a number to the end of the nugget name (.v#) allows the user to specify the version of the nugget that they would like to load.

#### loading nuggets

Loading a nugget:

```typescript
{hello} // loads the latest version of hello
```

Loading a specific version of a nugget:

```typescript
{hello.v1} // loads hello version 1
```

#### publishing nuggets

To publish a nugget, you use a similar format to loading with the addition of `.nug` and a space before it. Then, using the cursor, highlight the segment you wish to publish. With it still highlighted, press the codeButton.

```typescript
.nug {myNugget}
```

[↑ back to top](#top)

## :construction: abAction

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

## :construction: abPersonality

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: config

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: manifestation

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

### :construction: arm

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)

## :construction: abChannel

<div style="
    padding:12px;
    border-width: 1px;
    border-color: rgba(247, 238, 3, 0.2);
    border-style: solid;
    border-radius: 8px;
    background-color: rgba(247, 238, 3, 0.1);
    margin-bottom: 16px;
">🚧 Under construction</div>

[↑ back to top](#top)