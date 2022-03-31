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
这其中有两个问题
1. 会出现：`$i2 := $add.i64(3, 18446744073709551614);`的情况，也即将负数当成无符号数来进行处理了。
2. 偏移不对，即使这里`$i2 := $add.i64(3, -2);`即使变成了`$p3 := $add.ref($p0, $mul.ref($i2, 1));`也是不对的，实际应该是相对于$p1$进行长度为-2的偏移

下面是两个问题的原因
## 问题一
https://github.com/SpencerL-Y/SESL/blob/master/lib/smack/SmackRep.cpp#L963
问题主要在这个文件：
```cpp
        bool isUnsignedInst = false;
        if (opcode == llvm::Instruction::SDiv || opcode == llvm::Instruction::SRem) {
            isUnsigned = false;
        } else if (opcode == llvm::Instruction::UDiv ||
                   opcode == llvm::Instruction::URem ||
                   opcode == llvm::Instruction::Sub) {
            isUnsignedInst = true;
            isUnsigned = true;
        }

        return Expr::fn(opName(fn, {t}), expr(lhs, isUnsigned, isUnsignedInst),
                        expr(rhs, isUnsigned, isUnsignedInst));
```
这里，lhs和rhs用的同一个isUnsigned，如果op是减法，isUnsigned是true。因为二者共用isUnsigned，所以就会出现上面那种情况。
所以加个判断，判断一下二者的符号即可。
即将这种情况下的`expr(rhs, isUnsigned, isUnsignedInst)`变成`expr(rhs, false, isUnsignedInst)`问题就能解决。
## 问题二
可能由于某些pass进行了不精确的指针分析的结果。
使用原生llvm生成的.ll文件没有这个问题，具体如下：
```text
; Function Attrs: noinline nounwind optnone uwtable
define dso_local i32 @main() #0 {
  %1 = alloca i8*, align 8
  %2 = alloca i8*, align 8
  %3 = alloca i8*, align 8
  %4 = alloca i8, align 1
  %5 = call noalias i8* @malloc(i64 11) #2
  store i8* %5, i8** %1, align 8
  %6 = load i8*, i8** %1, align 8
  %7 = getelementptr inbounds i8, i8* %6, i64 3
  store i8* %7, i8** %2, align 8
  %8 = load i8*, i8** %2, align 8
  store i8 98, i8* %8, align 1
  %9 = load i8*, i8** %2, align 8
  %10 = getelementptr inbounds i8, i8* %9, i64 -2
  store i8* %10, i8** %3, align 8
  %11 = load i8*, i8** %3, align 8
  %12 = load i8, i8* %11, align 1
  store i8 %12, i8* %4, align 1
  ret i32 0
}
```
所以可能需要对之前一些llvm pass进行修改，才能做到支持：
```cpp
    *j = 'b';
    char* l = j - 2;
```
语句的功能。


