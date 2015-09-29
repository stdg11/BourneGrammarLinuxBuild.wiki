## Dotfiles

To enable users dotfiles to follow them as they use different machines we came up with the following solution:

Within the students NTFS home directory mounted at `~/Documents` is a folder called dotfiles. Upon logon the program `dotfiles` is run, this symlinks everything within the users `~/Documents/dotfiles` directory and backs up any replaced dotifles. We had to use this method as we encountered numerous issues mounting the students NTFS home directory at `/home/user/`. The NTFS home directory is hosted on a windows file server.

Create the following script at `/usr/bin/dotfiles`.

```bash
#!/bin/bash
## Variables
   dot_dir=~/Documents/dotfiles # dotfiles directory
   old_dir=~/Documents/dotfiles/backup # old dotfiles backup directory

   ## Create dotfiles_old
   mkdir -p $old_dir

   ## Change to the dotfiles directory
   cd $dot_dir
   ## Move any existing dotfiles in homedir to dotfiles_old directory,
   ##then create symlinks from the homedir to any files in the dotfiles directory specified in $files
   for file in *; do
       mv ~/.$file $old_dir/
       ln -s $dot_dir/$file ~/.$file
       done									      
```
Reminder: `chmod +x /usr/bin/dotfiles` (Make sure dotfiles is executable)

To ensure `dotfiles` runs on logon after the users home directory is mounted you need to create a desktop entry.

`/etc/xdg/autostart/dotfiles.desktop`

```bash
[Desktop Entry]
Type=Application
Exec=dotfiles
Name=dotfiles
Comment=Copy dotfiles from NTFS home directory
```
