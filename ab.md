<a id="top"></a>

<img alt="ab spinning" src="images/ab_idle.gif"></img>

# Overview <!-- omit from toc -->

AB is a set of tools that make building in CasualOS simple and user-friendly.
AB manifests itself as a spinning cube that can be interacted with. It's designed to be usable across a wide spectrum of device types including desktops, phones, tablets, and AR/VR headsets. Due to ab's device-agnostic focus, using ab is intentionally designed to be very simple: clicks/taps, as well as drags and drops. Beyond the physical interactions, ab will manifest its context-sensitive options in menus using the CasualOS menuPortal.

This document is intended to provide some context for the pieces that make up ab as well as how you can utilize the many tools it provides and extend it.

# Table of Contents <!-- omit from toc -->

> [!NOTE]
> Sections marked with :construction: are still being worked on.

- [abCore](#abcore)
- [abConfig](#abconfig)
  - [Tags](#tags)
    - [`abActiveDimension`](#abactivedimension)
    - [`abAllowChatBar`](#aballowchatbar)
    - [`abAlwaysStartAwake`](#abalwaysstartawake)
    - [`abBaseColor`](#abbasecolor)
    - [`abBaseStrokeColor`](#abbasestrokecolor)
    - [`abBlueprintColor`](#abblueprintcolor)
    - [`abBotSnapState`](#abbotsnapstate)
    - [`abBuilderIdentity`](#abbuilderidentity)
    - [`abGridSnapState`](#abgridsnapstate)
    - [`abListeningForFileUploads`](#ablisteningforfileuploads)
    - [`abPreferredAIModel`](#abpreferredaimodel)
    - [`abRecordKey`](#abrecordkey)
    - [`abRecordName`](#abrecordname)
    - [`allowChannels`](#allowchannels)
    - [`builderSkillArray`](#builderskillarray)
    - [`casualCatalogEnv`](#casualcatalogenv)
    - [`casualCatalogURL`](#casualcatalogurl)
    - [`initialBoot`](#initialboot)
    - [`playerSkillArray`](#playerskillarray)
    - [`subscriptionsEnabled`](#subscriptionsenabled)
    - [`toolbox_array`](#toolbox_array)
- [skills](#skills)
  - [abShell](#abshell)
    - [:construction: artifact](#construction-artifact)
    - [:construction: create](#construction-create)
    - [:construction: grid](#construction-grid)
    - [:construction: input](#construction-input)
      - [chat bar](#chat-bar)
      - [commands](#commands)
        - [add your own commands](#add-your-own-commands)
    - [:construction: search](#construction-search)
    - [:construction: store](#construction-store)
    - [:construction: utils](#construction-utils)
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

# abCore

abCore acts as the core/root of ab. It's primary purpose is to initialize ab and contain the functionality for loading ab skills that extend the functionality of ab. abCore is also where the functionality of updating ab at runtime occurs.

abCore can be accessed with the helper variable `ab` which is available to any scripts in CasualOS once the shouts `@onABInitialized`, `@onABAdded`, or the whisper `@onEggHatch` has occurred.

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

# abConfig

abConfig is the configuration aux for ab. abConfig is separate from abCore because abConfig is designed to be unique to each CasualOS environment. abConfig contains many tags that abCore and ab skills will read to setup functionality and behavior.

## Tags

### `abActiveDimension`

The dimension that ab was last manifested in.

| value | description |
| ----- | ----------- |
| Any String | The name of the dimension. |

[↑ back to top](#top)

### `abAllowChatBar`

Wether or not the ab chat bar is allowed to be opened. The chat bar is typically opened with the <kbd>`</kbd> key.

| value | description |
| ----- | ----------- |
| `true` | The ab chat bar is allowed. (default) |
| `false` | The ab chat bar is **not** allowed. |

[↑ back to top](#top)

### `abAlwaysStartAwake`

Wether or not ab will always wake up during boot regardless of if a pattern or ask was loaded during initial boot. This is ignored if `abSleep` is set to `true` on `configBot`.

| value | description |
| ----- | ----------- |
| `true` | ab will always wake up during boot. |
| `false` | ab will only wake if its during initial boot and a pattern or ask is not being loaded (default) |

[↑ back to top](#top)

### `abBaseColor`

The color that the manifested ab bot is.

> [!NOTE]  
> This is copied by abPersonality and customized by the user.  
> If you want the current value use `ab.links.personality.tags.abBaseColor`.

| value | description |
| ----- | ----------- |
| Any Color (RGB, Hex, Web color) | Any color that is in RGB format, Hexadecimal format (3 or 6 digit) or web color name |

[↑ back to top](#top)

### `abBaseStrokeColor`

The color of the stroke that the manifested ab bot is.

> [!NOTE]  
> This is copied by abPersonality and customized by the user.  
> If you want the current value use `ab.links.personality.tags.abBaseStrokeColor`.

| value | description |
| ----- | ----------- |
| Any Color (RGB, Hex, Web color) | Any color that is in RGB format, Hexadecimal format (3 or 6 digit) or web color name |

[↑ back to top](#top)

### `abBlueprintColor`

The color of the blueprint portal.

> [!NOTE]  
> This is copied by abPersonality and customized by the user.  
> If you want the current value use `ab.links.personality.tags.abBlueprintColor`.

| value | description |
| ----- | ----------- |
| Any Color (RGB, Hex, Web color) | Any color that is in RGB format, Hexadecimal format (3 or 6 digit) or web color name |

[↑ back to top](#top)

### `abBotSnapState`

Wether or not to enable bot face snapping when dragging bots.

| value | description |
| ----- | ----------- |
| `true` | Dragged bots can be snapped to other bot faces. (default) |
| `false` | Dragged bots will **not** snap to other bot faces. |

[↑ back to top](#top)

### `abBuilderIdentity`

The name that the ab will refer to itself as.

> [!NOTE]  
> This is copied by abPersonality and customized by the user.  
> If you want the current value use `ab.links.personality.tags.abBuilderIdentity`.

| value | description |
| ----- | ----------- |
| Any String | The name that ab will refer to itself as. |

[↑ back to top](#top)

### `abGridSnapState`

Wether or not to enable grid snapping when dragging bots.

| value | description |
| ----- | ----------- |
| `true` | Dragged bots can be snapped to grid. (default) |
| `false` | Dragged bots will **not** snap to grid. |

[↑ back to top](#top)

### `abListeningForFileUploads`

Wether or not users are able to upload files that are drag and dropped into the portal. If enabled and the drag and drop file is supported, it will be uploaded to the user's studio and a bot representing the uploaded file will be created in the current grid/map portal.

**Supported file types:**

- .jpg
- .jpeg
- .webp
- .gif
- .png
- .svg
- .glb
- .exr
- .gltf
- .aux \*
- .pdf \*\*
- .mp3
- .mp4
- .otf
- .woff

> \* .aux and .pdf files are not uploaded, they instead be parsed for bot data and if any is found will be created in the current inst.  
>
> \*\* only .pdf files created by using the pdf export functionality of [os.downloadBots](https://docs.casualos.com/actions/os/files/#os.downloadBots) are currently supported.

| value | description |
| ----- | ----------- |
| `true` | Supported files that are drag and dropped into the portal will upload. (default) |
| `false` | Drag and drop file upload is disabled. |

[↑ back to top](#top)

### `abPreferredAIModel`

The AI model name that the ab will prefer to use by default when `submitRequestGPT` is called. If one is not given CasualOS itself also has a built-in default AI model, but this is ab's own default.

> [!NOTE]  
> This is copied by abPersonality and customized by the user.  
> If you want the current value use `ab.links.personality.tags.abPreferredAIModel`.

| value | description |
| ----- | ----------- |
| Any String | The ai model name that ab will prefer to use by default in `submitRequestGPT`. |

[↑ back to top](#top)

### `abRecordKey`

The key for the public ab record. This should be a key to access the ab public record by the name of [abRecordName](#abrecordkey).

> [!IMPORTANT]
> It is **not** recommended to change this once it has been setup. Much of ab's file IO is dependent on this being static for the CasualOS environment.

| value | description |
| ----- | ----------- |
| Record Key | The record key for use to access the public ab record. Can be generated with for a given public record name using [os.getPublicRecordKey](https://docs.casualos.com/actions/os/records/#os.getPublicRecordKey). |

[↑ back to top](#top)

### `abRecordName`

The name of the public ab record. If a key is needed to access this record use [abRecordKey](#abrecordkey).

> [!IMPORTANT]
> It is **not** recommended to change this once it has been setup. Much of ab's file IO is dependent on this being static for the CasualOS environment.

| value | description |
| ----- | ----------- |
| Any String | The record name for the public ab record. |

[↑ back to top](#top)

### `allowChannels`

Wether or not ab channels are allowed to be used.

| value | description |
| ----- | ----------- |
| `true` | Channels are allowed (default) |
| `false` | Channels are **not** allowed. |

[↑ back to top](#top)

### `builderSkillArray`

An Array of ab skills to load at boot when running CasualOS in builder mode. Builder mode is enabled for CasualOS deployments that allow users to create experiences.

| value | description |
| ----- | ----------- |
| Array of strings | Array of ab skill names. |

[↑ back to top](#top)

### `casualCatalogEnv`

The environment to load files from in the casual catalog.

| value | description |
| ----- | ----------- |
| `prod` | Load casual catalog files from the production environment. |
| `dev` | Load casual catalog files from the development environment. |

[↑ back to top](#top)

### `casualCatalogURL`

The base URL of the casual catalog.

| value | description |
| ----- | ----------- |
| Any public URL | Base URL of the casual catalog. |

[↑ back to top](#top)

### `initialBoot`

Wether or not ab is to perform initial boot logic when the inst is loaded. This always becomes masked with `false` after ab has performed its initial boot.

| value | description |
| ----- | ----------- |
| `true` | ab will perform initial boot logic. (default) |
| `false` | ab will no longer perform initial boot logic. |

[↑ back to top](#top)

### `playerSkillArray`

An Array of ab skills to load at boot when running CasualOS in player mode. Player mode is enabled for CasualOS deployments that only allow users to use experiences.

| value | description |
| ----- | ----------- |
| Array of strings | Array of ab skill names. |

[↑ back to top](#top)

### `subscriptionsEnabled`

Wether or not subscriptions are enabled for the CasualOS environment that ab is being loaded in.

> [!IMPORTANT]
> It is **not** recommended to change this once it has been setup. This is just reference for ab to show proper functionality depending on how the CasualOS environment has been configured and does not generally change.

| value | description |
| ----- | ----------- |
| `true` | Subscriptions are enabled in this CasualOS environment. |
| `false` | Subscriptions are **not** enabled in this CasualOS environment.|

[↑ back to top](#top)

### `toolbox_array`

Array of toolkits to make available in the ab catalog menu.

| value | description |
| ----- | ----------- |
| Array of toolkit entries | List of toolkits to show in the ab catalog menu. |

**Toolkit entry:**

| field  | type | required | description |
| ------ | --------- | --- | -------------------------------------------------- |
| title  | `string` | No | Display-friendly name of the toolkit. Will use `name` if left undefined. |
| name | `string` | :white_check_mark: Yes | The name of the toolkit file. |
| studio | `false` or `string` | No | Wether the toolkit should be loaded from a specified studio. If left undefined or `false` will load from the casual catalog. |

**Example:**

```plaintext
🧬[
    {
        "title": "toolkit a",
        "name": "toolkit_a",
        "studio": false
    },
    {
        "title": "toolkit b",
        "name": "toolkit_b",
        "studio": false
    },
    {
        "title": "other tools",
        "name": "the_other_tools",
        "studio": "00000000-0000-0000-0000-000000000000"
    }
]
```

[↑ back to top](#top)

# skills

Skills are the components that ab loads to extend its capabilities.

## abShell

### :construction: artifact

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: create

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: grid

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: input

The input bot is where abShell houses its commands and chat bar functionality.

#### chat bar

The ab chat bar can be opened with either the <kbd>\`</kbd> key or by using the finger tap code <kbd>3</kbd><kbd>3</kbd><kbd>4</kbd><kbd>2</kbd> on a mobile device.  
The chat bar can be closed by pressing the <kbd>esc</kbd> key, click/tapping on an empty grid space.

The ab chat bar is primarily used for entering ab commands, but is internally just using [os.showChat](https://docs.casualos.com/actions/os/input/#showChat-options) and [os.hideChat](https://docs.casualos.com/actions/os/input/#showChat-options).

You can programmatically open/close the ab chat bar with `@abChatBarOpen` and `@abChatBarClose` respectively.

#### commands

AB Commands are built are terminal style commands that can be entered into the ab chat bar (<kbd>\`</kbd> key).

> [!TIP]
> `.help` in the ab chat bar shows a full list of available commands.

<img alt="ab spinning" src="images/ab_chat_bar_help.gif"></img>

##### add your own commands

AB Commands system is extensible, allowing users to add their own commands.

1. Listen for `@onABCommandsManagerCreated`
2. `@onABCommandsManagerCreated` will be passed an instance of `ABCommandsManager`

```typescript
// at the top of your `@onABCommandsManagerCreated` tag:
const abCommandsManager: ABCommandsManager = that;
```

3. Add your own commands like so:

<!--- cSpell:disable (contains lorem ipsum text) --->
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

### :construction: search

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: store

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: utils

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

## :construction: abInterface

> [!WARNING]
> This section is under construction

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

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

## :construction: abPersonality

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: config

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: manifestation

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

### :construction: arm

> [!WARNING]
> This section is under construction

[↑ back to top](#top)

## :construction: abChannel

> [!WARNING]
> This section is under construction

[↑ back to top](#top)