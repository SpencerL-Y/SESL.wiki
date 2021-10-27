1. memleaks_test18_3.i
1. memleaks_test18_3.i

# 获取原变量名

## 对应原理

通过llvm.dbg.value来对应。
**Example 1-source**：

```cpp
int nnum = *(j+1) + (-1);
```

**Example 1-ll**

```llvm
...
%9 = add nsw i32 %8, -1, !dbg !32, !verifier.code !15
call void @llvm.dbg.value(metadata i32 %9, metadata !33, metadata !DIExpression()), !dbg !21, !verifier.code !15
...
!33 = !DILocalVariable(name: "nnum", scope: !17, file: !1, line: 159, type: !5)
```

通过metadata进行对应

## 处理代码

**SmackInstGerator.cpp**

```cpp
void SmackInstGenerator::visitDbgValueInst(llvm::DbgValueInst &dvi) {
  SDEBUG(errs() << "visitDbgValue" << "\n");
  processInstruction(dvi);
  if (SmackOptions::SourceLocSymbols) {
    Value *V = dvi.getValue();
    const llvm::DILocalVariable *var = dvi.getVariable();
    // 新添加的部分
    errs() << "Var name： " << var->getName()  << "\n";  //获取预案变量名
    if (naming->hasName(*V)) { //hasName()函数需要自己添加，判断一下boogie有没有对当前的Value新建一个名字
        //如果naming中已经处理过对应的Value，那么可以找到对应的boogie变量名
        errs() << "Has Name!" << naming->get(*V) << "\n";
    }
    ...
  }
}

```

## 存在问题

如果直接加在SmackInstGenerator::visitDbgValueInst函数中，对于一些变量赋值会存在问题。

**Example 1-source**：

```cpp
int num = 5;
```

**Example 1-ll**

```llvm
  call void @llvm.dbg.value(metadata i32 5, metadata !20, metadata !DIExpression()), !dbg !21, !verifier.code !15
  %1 = sext i32 5 to i64, !dbg !22, !verifier.code !15
```

这样按照顺序visit的时候，会现visit到debug语句，再visit下面的语句

所以visit debug语句的时候(metadata i32 5)的值还没有经过boogie处理，所以找不到对应的原变量的名字。

解决方法：

1. 可以考虑最后遍历一遍dbg语句进行处理