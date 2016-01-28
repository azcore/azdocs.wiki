# gdb调试c和汇编
gdb支持源码级调试。这里演示一个c程序的汇编调试过程。
* 写一段c代码

$vim hello.c
    
    int main(void)
    {
      int i = 0;
      i++;
      return 0;
    }
    
* 编译

$gcc -g -o hello.o hello.c

* 调试

$gdb hello.o

* 输入断点

(gdb) break main
* 开始运行
(gdb) run
* 显示汇编代码。
(gdb) disassemble

默认的汇编语言编码是att模式。你可以手动修改为intel风格。

(gdb) set disassembly-flavor intel
* 重新显示汇编代码。
(gdb) disassemble

```    
Dump of assembler code for function main:<br>
   0x0000000100000f70 <+0>:	push   rbp<br>
   0x0000000100000f71 <+1>:	mov    rbp,rsp <br>
=> 0x0000000100000f74 <+4>:	xor    eax,eax <br>
   0x0000000100000f76 <+6>:	mov    DWORD PTR [rbp-0x4],0x0<br>
   0x0000000100000f7d <+13>:	mov    DWORD PTR [rbp-0x8],0x0<br>
   0x0000000100000f84 <+20>:	mov    ecx,DWORD PTR [rbp-0x8]<br>
   0x0000000100000f87 <+23>:	add    ecx,0x1<br>
   0x0000000100000f8d <+29>:	mov    DWORD PTR [rbp-0x8],ecx<br>
   0x0000000100000f90 <+32>:	pop    rbp<br>
   0x0000000100000f91 <+33>:	ret<br>
End of assembler dump.<br>
```  

 => 是当前即将执行的汇编指令

* 打印 rbp的值。(print 可以用 p代替)
(gdb) print $rbp  

* 执行到下一条命令
(gdb) nexti
* 遇到一个函数调用的时候（汇编指令是 call），进入函数？

(gdb) stepi
* 结束函数

(gdb) finish

* 指定指令上加断点:add    ecx,0x1<br>
(gdb) break *0x0000000100000f87  或者 (gdb) break 7  设置断点，在源程序第7行处。

* 直接运行到上述断点处

(gdb) continue

在此处，查看ecx寄存器的值。

(gdb) print $ecx

然后，执行nexti 可以再次检查，ecx的值是不是变为了0x1。

(gdb) print $ecx

直观一点，直接使用符号，查看i的值知否为1

(gdb) print i

$9 = 1

gdb用法参考http://www.linuxidc.com/Linux/2013-06/86044.htm