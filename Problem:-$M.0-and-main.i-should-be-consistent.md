A bug caused by feature of SMACK. 

SMACK use DSA to split the region and sometimes split a region for global variable. 

If the variable is used to obtain its address, it will appear in the global declarations.

When storing some data to the address, the corresponding region variable $M.0 should also be modified for consistency.
