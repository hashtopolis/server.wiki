TODO: here write about options which can be used on the client (for example nocheck etc.)

# old

The Hashtopussy agent (client) has several command line parameters you can use to alter the behaviour of the agent. Those parameters are invoked as standalone words without prefixes like dash, etc. 

### debug 

Invoking this parameter will force Hashtopussy to print all Hashcat output to screen as well as invoked Hashcat command lines.
Use this if you are suspecting bad parameters passed to Hashcat or Hashcat outputting garbage.

### eventmode 

In the Event mode, Hashtopussy won't start cracking immediately. 
Instead, it will create file event_ready and wait for you to delete it. 
Once you delete it, it will start cracking and will continue to crack as long as there are unfinished tasks. 
When all work is completed, Hashtopussy will create file event_idle and wait for more work again. 
You can use these files to wrap your own scripts around Hashtopussy to, for example, 
use your GPU on other purposes in the meantime when there is nothing to crack.

### nocheck 

This parameter assumes you know what you are doing make sure you have a working environment before running nocheck 
This parameter disables driver version checking and also disables hashcat downloading. 
You need to manually download and extract hashcat into the hashcat directory. 
This enables hashtopussy to support HC3.0 and CPU only machines if you are having issues try nocheck!

