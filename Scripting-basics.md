## Editing scripts

You can write Infusion scripts in [C# language](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) or more strictly speaking in [C# script](https://msdn.microsoft.com/en-us/magazine/mt614271.aspx) variant of the language. You can get a quick introduction to the language from this nice [C# tutorial](http://csharp.net-tutorials.com/), or if you are willing to invest much more time, you can become a master of C# after reading a Jon Skeet's book [C# in Depth](https://www.manning.com/books/c-sharp-in-depth-fourth-edition) to master the language.

C# script files have `.csx` extension. You can edit them in any editor of your choice. [Visual Studio](https://www.visualstudio.com/vs/community/) and [Visual Studio Code](https://code.visualstudio.com/) are most favored editors for C#. But you can use any other editor, even _Notepad_ if you like.

The best part is that Infusion contains a decent text editor with syntax highlighter and code completion and is very well integrated with Infusion and allows you to write, test and fine tune your scripts at a rapid pace. To open the integrated editor:

1. Switch to Infusion console.
1. Type: `,edit`.
1. Press enter.

This runs `,edit` command which opens the integrated editor:

[[scripting-basics-empty-editor.png|Empty editor]]

> Note: if you haven't set the initial script path, you can do that on [[Infusion launcher window|getting-started#starting-ultima-online-client-with-infusion]] or by running command `,load <absolute path to initial script file>`.

You can create a new file by using `Ctrl+N` hotkey or you can open already existing script files:

1. Click on vertically oriented `Scripts` tab at the top left border of the editor window.
1. Double-click a script file from the list, for example `startup.csx`.

You should see a script file similar to this:

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using Infusion.Proxy;
using Infusion.Packets;
using Infusion.Proxy.LegacyApi;
using Infusion.Packets.Parsers;
using Infusion.Gumps;
using static Infusion.Proxy.LegacyApi.Legacy;
```

Let's skip the meaning of this code for now. Put cursor at the end of the file and type:

```csharp
Say("Hello World!");
Say("Good morning!");
```

You can press `F5` key and Infusion executes whole script file and the script forces your character to say "Hello World!" and "Good morning!".

Now, select the first line with "Hello World!" greeting:

```csharp
Say("Hello World!");
```

If you press `F5` key. Infusion executes just the selected line and ignores the rest of the script file. Your character says just "Hello World!" this time.

## Commands

- How to register command.
- Command documentation and help
- changing commands, change method, but command behaves as before the change

## Modifying scripts and commands

- `,reload` to reload initial script.
