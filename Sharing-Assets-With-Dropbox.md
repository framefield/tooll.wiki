For sharing files assets like Textures and other binary files with a team, we highly recommend Dropbox. The following chapter describes, how to set this up.

# Install Dropbox and get an account
# Create a new folder and invite your team-members
# Use mlink to create a hard-link from the dropbox folder:
  1. On Windows 7 Click "Start". On Windows 8 press [win]+Q 
  2. Type `cmd`
  3. Press CTRL+Shift+Enter
    - Terminal opens with Admin rights
  4. Type the following, changing the `<TERMS>` to your configuration.

  cd <INSTALL_DIRECTORY>\Tooll2
  mklink /d "assets-new" "c:\Users\<YOUR_USER_NAME>\Dropbox\T2\Tooll2\assets\"


However, in the long run we'll think over a better implementation for this. Maybe with git LFS or another hash-based versioning method.