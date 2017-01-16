# Shortcuts
Preferences > Key Bindings

Shortcut | Purpose
---------| -------
**Ctrl + w** | Close the file
Ctrl + Shift + t | Open recently closed file
Alt + 1:9 | Switch to certain tab
Ctrl + Page Up/Page Down | Move between opened tabs
**Ctrl + Tab** | Switch between tabs
**Ctrl + P** | Opens searchable window with all opened tabs 
F6 | Turn on\off spell checking
Ctrl + ] | Indent selected block of text
Ctrl + [ | Unindent selected block of text
Edit > Line > Reindent | Autoindet selected block of text
**View > Layout** | Change the layout of the editor
Ctrl + 1:9 | Switch between columns in multi column view
**File > New View into File** | Opens another view of the same file
Ctrl + Alt + P | Switch between Projects
Ctrl + F | Search in opened file
Up|Down Arrows | Move Up and Down in search results
Ctrl + i | Search as navigation
Ctrl + h | Search and replace
Ctrl + Shift + f | Find in the directory or in multiple files
F4 | Move through results of the last search

## Selection
Shortcut | Purpose
---------| -------
`Alt + Shift + <-|->` | Select text by word
`Ctr + D` | Select Word
`Ctrl + L` | Select Line
`Ctrl + Shift + a` | Select html tag
`Ctrl + Shift + m` | Select everything in brackets
`Ctrl + Shift + j` | Select by indentation 
`Ctrl + Shift + Space` | Select by current scope


# Installing Plugins
[Package Control](https://packagecontrol.io/) - Sublime Text package manager

Search for "Package Control: Install Package" by invoking `ctrl+shift+P`

Popular Plugins - https://packagecontrol.io/browse/popular

## Spell-Check in Sublime Text

![spell-check in action](http://i.imgur.com/Fa8OZSA.png)

You can enable spell-check in user settings by editing the respective file `Preferences > Settings - User`:
```js
{
    "spell_check": false
}
```

You should also specify a dictionary in your user settings, US English is enabled by default:
```js
    // Word list to use for spell checking
    "dictionary": "Packages/Language - English/en_US.dic",
```
You can download other dictionaries on GitHub - [Sublime Text \ Dictionaries](https://github.com/titoBouzout/Dictionaries)

To change dictionary go to `View > Dictionary` and choose what you need

To active it press `F6` or user Main Menu `View > Spell-Check`

Source: [Jakub Jedryszek`s blog post](http://jj09.net/spell-check-in-sublimetext/)