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

There's some thing confusing:
```cpp
 int main(){
      static int* j;
      char* test = &j;
      int** a = &j;
      *a = malloc(8);
      assert(a);
      j = malloc(4);
      *j = 10;
      *test = 'a';
 }
```
Hers's the bpl:
```
procedure {:entrypoint} main()
  returns ($r: i32)
{
  var $p0: ref8;
  var $p1: ref32;
  var $i2: i32;
  var $p3: ref8;
  var $p4: ref32;
  var $p5: ref32;
$bb0:
  assume {:sourceloc "../testcases/printtest/exec.c", 33, 12} true;
  call {:cexpr "smack:entry:main"} boogie_si_record_ref(main);
  assume {:sourceloc "../testcases/printtest/exec.c", 33, 12} true;
  call $p0 := malloc(8);
  assume {:sourceloc "../testcases/printtest/exec.c", 33, 12} true;
  $p1 := $bitcast.ref.ref($p0);
  assume {:sourceloc "../testcases/printtest/exec.c", 33, 10} true;
  $M.0 := $store.ref($M.0, main.j, $p0);
  assume {:sourceloc "../testcases/printtest/exec.c", 34, 7} true;
  call $i2 := assert_.ref(main.j);
  assume {:sourceloc "../testcases/printtest/exec.c", 35, 11} true;
  call $p3 := malloc(4);
  assume {:sourceloc "../testcases/printtest/exec.c", 35, 11} true;
  $p4 := $bitcast.ref.ref($p3);
  assume {:sourceloc "../testcases/printtest/exec.c", 35, 9} true;
  $M.0 := $store.ref($M.0, main.j, $p3);
  assume {:sourceloc "../testcases/printtest/exec.c", 36, 8} true;
  $p5 := $load.ref($M.0, main.j);
  assume {:sourceloc "../testcases/printtest/exec.c", 36, 10} true;
  $M.1 := $store.i32($M.1, $p5, 10);
  assume {:sourceloc "../testcases/printtest/exec.c", 37, 13} true;
  $M.0 := $store.i8($M.0, main.j, 97);
  assume {:sourceloc "../testcases/printtest/exec.c", 38, 2} true;
  $r := 0;
  return;
}
```
Currently no such counterexample is found, this problem is delayed.