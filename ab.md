# Overview

ab is many things

<img width="1032" height="395" alt="image" src="https://github.com/user-attachments/assets/1b0bc2d8-80c2-4387-aed1-dd482632e30f" />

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
