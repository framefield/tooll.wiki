We announce [new versions](https://github.com/framefield/tooll/releases) of TOOLL.io on the site and on github. Just download and unpack the archive. Until we have an automatic update procedure, you have to migrate you projects manually. 

Manual Migration to a new Version
-------------------------
1. Download the new release and unpack into a new directory
2. Copy (and override) the following directories from your old Tooll-Installation:
  - `Config/*` - your settings
  - `Operators/*` - sorting the ops is tricky. If in doubt, copy the new Operators-Directory into your current directory. This will basically override the updated, add the new operators but keep yours. That said, be careful to change Operators in the `lib.`-namespace.
  - *your assets* - you project files 

