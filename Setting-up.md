# Setting permissions

To give users read/write access to directory:

1. Set the group of all files/folders
   ```
   chgrp -R groupname .
   ```
2. Set all files/folders to be group writeable
   ```
   chmod -R g+rw .
   ```
3. Set the SetGID of all directories (so that any new files inherit the group)
   ```
   find . -type d -exec chmod g+s {} \;
   ```
4. Set the access control list (ACL) so that any new files are writeable by the group:
   ```
   setfacl -d -m group:groupname:rwx .
   ```
