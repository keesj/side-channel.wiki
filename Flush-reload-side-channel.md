Over the last few year more attacks have been created that explore cache behaviour. These type of attacks normally run on the same physical machine as the target but might run on a different virtual machine. 

They exploit the fact that getting data from cache is faster compared to getting the data from memory. By targetting (flusing) some cache lines one can obeserve the behaviour of other applicatons (specially if they where running from the same memory location).

This has been use to let different proceses communicate with eachtother but also find the ssh keys used in a different process.


# Resources
* [VUSEC](https://www.vusec.net/projects/#side-channels) has done quit some work on this.
* http://www.theregister.co.uk/2017/07/04/gnupg_crypto_library_cracked_look_for_patches/