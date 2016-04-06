#Future UI Improvements //_neeca
just wanted to add this page for some things i would like to alter and/or add

- i gonna try to keep this up-to-date
- if i have a new idea, i gonna add it here (or should i do that somewhere else?)

## minor stuff
### layouts
* save current layout on shutDown and load it on startUp

> gonna save it `<Layouts><LastLayout>`...here...`</LastLayout><Layout name="1"/>[...]</Layouts>`

* add a right-click menu
  * `delete layout`, that allows you to delete layouts in-between and not only the last one
  * `rename`, not actually needed, but hey... whatever ;D
  * what else?
* maybe a drag&drop-option to organize the layouts 
* Add Color and Composition views to the View menu 

____

# mammut stuff
### default shortcuts handler
* create an .xml where all shortcuts are saved and can be organized
* add a shortcut-organizer UI

### default layout handler
* create an .xml where all layout-settings are saved and can be organized
* add a layout-organizer UI

____

i think this stuff needs a little bit more of an explanation. This is one of the things i had in mind, when i decided to start coding again:

i want to save some default settings, that can be checked by **any** program, where the end_user can decide how he likes to have his layout and shortcuts. Background_color, text_color, text_fond, text_size ... (the list goes on and on and on^^)

> i know that some programs *need* to have very specific shortcuts and/or layout, but in most cases it is not thaaat important. A lot of times programs use different shortcuts for the same action (for example: open in new tab). If a program/developer things, he has to alter the shortcuts/layout from the default settings, i would save it in the same .xml under a `<alt><prog name="progName">...alter dis stuff...</prog></alt>`-note or something

I would love to see some kind of "unified" handling of these things. (I know it most likely will never happen~~, but i still wanna try, start, and test around with this :])

- i'm pretty sure there were people trying to do something like this already, but they failed because no prog actually looked for it :D 
- i would do this under a different namespace `cO.Layout` and `cO.Shortcuts`
- and save the .xml into `%USER%\.cO\layout\` and `%USER%\.cO\shortcuts\` (no idea where to save it under linux and mac)
  - cO for `creative Organisms` - a loose handle/group i wanna bring into being x'D

i know i'm missing a lot of details, but i don't wanna spam too much here. i think i would have to create a new project page for this anyway - but i am not at that point, yet. (if i ever reach that point... at all xD)

> i would like to start this with the shortcut handler, maybe even still under your namespace, but design it so that i can migrate and expand it pretty easily.

> UPDATE: nope... the graphics are first, because i'm gonna try to migrate dis to the AvalonDock2 version... maybe that one is a bit better than the current 1.3.0 version (very slow, seems even buggy)

my loose To-Do:
- [x] Add ColorPicker to _View
- [ ] Add CompositionView to _View *-> delayed*
- [ ] add CheckBox for "evaluate onSelection" - the "S"-thingy from werkkzeug *-> delayed*
- [ ] load default/LastLayout on startUp *-> delayed*
- [ ] migrate to AvalanDock2