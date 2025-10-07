- set : check your path from the command line
- ver : determine the operating system (OS) version
- systeminfo : command to list various information about the system such as OS information, system details, processor and memory. 

- ipconfig : check your network information
   - /all : more informations

- cd : without parameters to display the current drive and directory

- dir :  child directories
    - dir /a - Displays hidden and system files as well.
    - dir /s - Displays files in the current directory and all subdirectories.

- tree : to visually represent the child directories and subdirectories.
- mkdir : make directory
- rmdir : remove directory

- type : View text file in CMD
- move : Move file
- del (erase) : delete a file
- * to refer to multiple files. 

- tasklist : List running process
   - tasklist /? : help 
   - tasklist /FI "imagename eq sshd.exe" : Note that /FI is used to set the filter image name equals sshd.exe.
- taskkill /PID target_pid : terminated a process


- chkdsk: checks the file system and disk volumes for errors and bad sectors.
- driverquery: displays a list of installed device drivers.
- sfc /scannow: scans system files for corruption and repairs them if possible.

## Network Troubleshooting 
- pîng 
- tracert
- nslookup
- netstat :  This command displays current network connections and listening ports
    -a displays all established connections and listening ports
    -b shows the program associated with each listening port and established connection
    -o reveals the process ID (PID) associated with the connection
    -n uses a numerical form for addresses and port numbers
 (we can do netstat -abon) 

