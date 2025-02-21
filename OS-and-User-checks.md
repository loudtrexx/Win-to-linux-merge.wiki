After running the program it'll check if you are running the Linux kernel. If the program detects something else than the Linux kernel, it gives out a statement like "You are running {os} {version} this program is made for GNU/Linux" and exits the script. 

After successfully verifying you are running Linux kernel, the script will check if you are running it as superuser. 


Why these checks? Because the program is made with linux in mind (gives the name Windows **TO** Linux) and there's no reason for CLI program to be on Windows or OS X.