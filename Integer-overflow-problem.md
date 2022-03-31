Smack前端进行整数翻译，会出现错误。
具体例子如下:
```cpp
int main(){
    char *i = malloc(11*sizeof(char));
    char *j = i + 3;
    *j = 'b';
    char* l = j - 2;
    char load = *l;
    // free(i);
}
```
翻译出来的bpl为：
```text
onst main: ref;
axiom (main == $sub.ref(0, 1032));
procedure {:entrypoint} main()
  returns ($r: i32)
{
  var $p0: ref8;
  var $p1: ref8;
  var $i2: i64;
  var $p3: ref8;
  var $i4: i8;
$bb0:
  call {:cexpr "smack:entry:main"} boogie_si_record_ref(main);
  call $p0 := malloc(11);
  $p1 := $add.ref($p0, $mul.ref(3, 1));
  $M.0 := $store.i8($M.0, $p1, 98);
  $i2 := $add.i64(3, 18446744073709551614);
  $p3 := $add.ref($p0, $mul.ref($i2, 1));
  $i4 := $load.i8($M.0, $p3);
  call {:cexpr "load"} boogie_si_record_i8($i4);
  $r := 0;
  return;
}
```
其中，会出现：
`$i2 := $add.i64(3, 18446744073709551614);`

