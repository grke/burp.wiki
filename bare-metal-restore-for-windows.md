# Bare Metal Restore, for Windows

This is based on http://burp.grke.net/txt/baremetal-windows7.txt
        
## prepare

    install burp on the admin box
    
    install one of these on an admin box
        ADK (windows 8)
        http://www.microsoft.com/en-us/download/details.aspx?id=30652
        
        AIK (windows 7) 
        http://www.microsoft.com/download/en/details.aspx?displaylang=en&id=5753
        
        You should use the latest one. The windows 8 version works for win8 or older (win7, xp, etc.).
        
        Maybe another boot CD will do also. Basically all that is requires is that it has
            diskpart
            burp
            
            (maybe even a Linux CD would work)
            The other things needed (eg. "bootrec /rebuildbcd") can be done from the windows install CD.
    
    create and mount the winpe boot CD
        on the admin box, run "Deployment and Imaging Tools Environment" with administrator rights
        > copype.cmd amd64 c:\winpe_amd64
        > cd c:\winpe_amd64
        > copy winpe.wim media\sources\boot.wim
        > dism /mount-wim /wimfile:media\sources\boot.wim /index:1 /mountdir:mount
        
    put burp on the CD (this assumes you have the burp client installed on the admin box)
        > cd \Program Files
        
        Back up the old burp client, so a burp restore can be built in the default location (workaround for hardcoded paths)
        > xcopy /E Burp BurpClient
            Does BurpClient specify a file name
            or directory name on the target
            (F = file, D = directory)? D
            
        Prepare the BurpRestore directory (currently named Burp)
        > cd Burp
        > del ssl_cert*
        > del CA\*
        > notepad burp.conf
            make sure the burp.conf has the right user name and password that the server will accept for a restore (burp-server.conf has a line like "restore_client = restore")
            set cname/username to "restore"
        > bin\burp -a l
            this will generate the SSL keys
            if there are problems here, you can 
                go on the server in the /etc/burp/CA directory 
                "rm restore.*" 
                edit index.txt to remove the "restore*" lines
                retry
        > cd ..
        > move Burp "C:\winpe_amd64\mount\BurpRestore"
        
        Put the old burp client back where it goes
        > move BurpClient Burp
        
        Finish the BurpRestore setup by setting the correct paths as they are when you are booted on the CD
        > cd "C:\winpe_amd64\mount\BurpRestore"
        > notepad burp.conf
            s|C:/Program Files/Burp|X:/BurpRestore|
        > cd ..\..

    unmount and create iso
        > dism /unmount-wim /mountdir:mount /commit
        > oscdimg -n -betfsboot.com media burprestore2_amd64.iso
    
    burn the iso to a CD to use it in physical machines, or test it in a virtual machine
    
    Remember this CD has the restore user password and private keys on it, so keep it secure.
        
## backup
    Obviously for a bare metal restore to work, you should include the whole operating system volume.

    Here is an example client file.
        include = C:/

        # test stuff
        include = C:/backuptest
        exclude_regex = "[A-Z]:/backuptest/testdir[a-z]xclude"

        # temp stuff
        exclude_regex = "[A-Z]:/Users/[^/]+/AppData/Local/Temp"
        exclude_regex = "[A-Z]:/Documents and Settings/[^/]+/Cookies"
        exclude_regex = "[A-Z]:/Documents and Settings/[^/]+/Recent"
        exclude_regex = "[A-Z]:/Documents and Settings/[^/]+/Local Settings/Temp"
        exclude_regex = "[A-Z]:/iobw.tst" # iometer test file

        # system stuff that is not important in a restored system
        exclude_regex = "[A-Z]:/RECYCLER"
        exclude_regex = "[A-Z]:/pagefile.sys" # swap file (windows xp, 7, 8)
        exclude_regex = "[A-Z]:/swapfile.sys" # swap file?? (windows 8)

        # note that we are backing up C:/System Volume Information"

        # These are always open and unable to be backed up
        exclude_regex = "[A-Z]:/Documents and Settings/All Users/Application Data/Microsoft/Network/Downloader/qmgr[01].dat"


## restore
    boot the CD
    
    create file system
        > diskpart
        DISKPART> select disk 0
        DISKPART> create partition primary
        
        TESING: select partition 1
        
        DISKPART> active
        DISKPART> assign letter=C
        DISKPART> format fs=ntfs quick
        DISKPART> detail disk
        DISKPART> exit

    run restore
        > x:
        > cd \BurpRestore
        
        just a test
        > bin\burp -a l -c burp.conf -C $name
        
        run restore (the -f is optional; if it fails, try without)
        > bin\burp -a r -f -c burp.conf -C $name
            be patient... takes long
        > c:
        > cd \windows\system32
        > shutdown /r
            takes very long to actually shut down... put in the regular windows CD while you wait
        
    run from regular windows install CD in repair mode "command prompt"
        > diskpart
        DISKPART> select disk 0
        DISKPART> select partition 1
        DISKPART> active
        DISKPART> exit
        > bootrec /rebuildbcd
        
        (in win8) close the command prompt by clicking X, then click "continue to your OS" or something like that, and it will reboot
        
        ** When testing win8 final 64 bit, I forgot to do "bootrec /rebuildbcd" and ran repair instead, which seemed to work
        
    for windows 7 and 8
        run the install CD's automatic repair 2 times, then reboot to your OS. Don't run it from the same boot as the "bootrec" stuff above or it won't properly detect windows to repair it; it will fail saying it can't fix the problem "Missing BootMGR".
    
        test install:
            firefox (probably only file config, plus default browser set)
            burp (includes scheduled task)
            .... (something that relies on the registry...)
            
        I found this works well. It seemed like a perfect restore on windows 8 and 7. Only Windows 8 preview had issues. And also unlike the howto url above, there were no strange files in C:\
        
    If something goes wrong 
        (for when the OS does not work properly, but it boots)
        Try this backup plan which creates an incomplete but pretty good system (OS works, but some apps relying on the registry need reinstall).
        
        In my testing with windows 8 release preview, the system would crash and reboot every few minutes, but worked fine with windows 8 final. So for win8 preview, I needed to fix with these steps.
        
        The fix:
            run "refresh"
                boot the installer disk
                run repair mode "refresh" (consider this the 'rebuild the registry and delete all your installed stuff' mode)
                boot into OS to finish the "refresh", boot again until you have the login screen
                log in, and wait for the process to complete
            boot the BurpRestore disk again
            repeat the restore without using the "-f" option
                This might be quicker than a full restore. Ideally it would only restore OS stuff (Windows, Program Files) without overwriting other large files on your disk.
            reboot into OS
