A bug caused by feature of SMACK. 

SMACK use DSA to split the region and sometimes split a region for global variable. 

If the variable is used to obtain its address, it will appear in the global declarations.

When storing some data to the address, the corresponding region variable $M.0 should also be modified for consistency.


Perhaps related codes:
SmackInstGenerator.cpp
```cpp
    for (auto m : rep->memoryMaps())
      args.push_back(Expr::id(m.first));
```
related rename function:
```cpp
    std::string SmackRep::memReg(unsigned idx) {
        return indexedName(Naming::MEMORY, {idx});
    }
```
get Region index via function 
```cpp
rep->memPath(P)
```