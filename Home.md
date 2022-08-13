# GDB Commands

`set disassembly-flavor intel` - **Setting the intel syntax.**

`run or r` - **run the binary inside gdb.**

`break * <memory-address>` -  **Setting a break point at given memory address.**

`break <function-name> `- **Setting break point at given function name.**

`info registers or i r` - **Getting information of each registers.**

`i r <register>` - **Getting information of a particular register.**

`x/o <memory-address>` - **Examining memory address in octal format.**

`x/x <memory-address>` - **Examining memory address in hexadecimal format.**

`x/u <memory-address>` - **Examining memory address in unsigned base10 decimal format.**

`x/t <memory-address>` - **Examining memory address in binary format.**

`x/o $<register>` - **Examining memory address which register is pointing to in octal format.**

`x/x $<register>` -**Examining memory address which register is pointing to in hexadecimal format.**

`x/u $<register>` - **Examining memory address which register is pointing to in unsigned base10 decimal format.**

`x/t $<register>` - **Examining memory address which register is pointing to in binary format.**

`x/xb <memory address>` - **Examine byte length of 1 byte and display it in hexadecimal format.**

`x/xh <memory address>` - **Examine byte length of 2 byte and display it in hexadecimal format.**

`x/xw <memory address>` - **Examine byte length of 4 byte and display it in hexadecimal format.**

`x/xg <memory address>` - **Examine byte length of 8 byte and display it in hexadecimal format.**

`x/xb $<register>` - **Examine byte length of 1 byte and display it in hexadecimal format at memory address register is pointing to.**

`x/xh $<register>` - **Examine byte length of 2 byte and display it in hexadecimal format at memory address register is pointing to.**

`x/xw $<register>` - **Examine byte length of 4 byte and display it in hexadecimal format at memory address register is pointing to.**

`x/xg $<register>` - **Examine byte length of 8 byte and display it in hexadecimal format at memory address register is pointing to.**

`nexti` - **Moving Instruction Register by one step**

`stepi` - **Step into function**

`continue` - **Continue executing instruction until next breakpoint.**

`x/s <memory-address>` - **Examining value at memory address in ascii format.**

`shell <command>` - **Execute OS commands.**

`awatch <variable>` - **Pauses whenever the value is read/written in variable. Condition: variable is need to be in scope.**

`rwatch <variable>` - **Pauses only when variable is read.**

`catch syscall [name|number]` - **Pauses whenever the syscall is called.**

`info breakpoints` - **Getting information of all breakpoints.**

`jump [line|address]` - **Jumps at specified line or address.**

`catch [load|unload]` - **Breaks whenever a library is loaded or unloaded.**

`info [local|variable]` - **Getting info about local variable in current stack and global variables**













