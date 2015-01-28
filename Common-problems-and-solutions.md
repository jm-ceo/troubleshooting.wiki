This document aims to help solve commonly-occurring problems by explaining the cause and linking to the solution page.

------

## Problem: Every web-page looks broken/doesn't load the CSS/looks like it's from the 90's.
**Cause:** This is caused by one of two things: either the system's time is set incorrectly, or the Zscaler certificates aren't installed.  
**Solution:** [Reset system time](https://github.com/jm-ceo/troubleshooting/wiki/Procedure:-Reset-system-time), or install Zscaler certificates. 

------

## Problem: I've installed the Zscaler certificates, but I still get certificate security/trust issues in Chrome/Firefox/Safari/IE.
**Cause:** This is caused by the system time being incorrect.  
**Solution:** [Reset system time](https://github.com/jm-ceo/troubleshooting/wiki/Procedure:-Reset-system-time). 

------

## Problem: A program on my computer needs to access the internet, but is being blocked.
**Cause:** As you can probably guess, the server that your program is trying to access is blocked. However, it can be hard to find exactly *what* server is being blocked, or if it's just down.  
**Solution:** Trace network activity, then contact helpdesk and ask for the server/site to be unblocked.

