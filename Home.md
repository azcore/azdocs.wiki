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

$gcc -o hello.o hello.c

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
    ---Type <return> to continue, or q <return> to quit---<br>
    End of assembler dump.<br>

 => 是当前即将执行的汇编指令