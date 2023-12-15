# Welcome to the SyncDroid wiki!
SyncDroid is a simple application, so for now all usage information is on this page.  
If necessary, this will be expanded later on.  

## Usage

Launch SyncDroid as instructed in the README, and ensure either Apache FTP server or your personal FTP server is up and running.  
For the purposes of the instructions below it is assumed that you are using the included Apache FTP server.

### Connecting to a server
- Menu Bar > Connect > Set FTP Server
- Enter IP: `127.0.0.1` and Port: `2121`
- Enter username: `dev` password: `development`
- Hit connect.  

### Synchronization
There are two views/panes - local and remote. Once you are connected to an FTP server the root directory will be listed in the right-side pane.
- You may use the `...` button to select any local directory you like. The contents of the files will appear on the left-side pane.
- The `Synchronize` button will sync the selected local folder to the FTP server. A new folder with the name of the local one will be created, if it doesn't exist.
    - Hitting `Synchronize` after files have been transferred will check for changes in the local files and transfer them.  
  
Application may hang while reading a large local folder or transferring files to the server. Please be patient, the application is not stuck and it is working!