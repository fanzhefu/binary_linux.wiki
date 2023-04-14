### file
Help to determine the file type.<br>
`$ file /bin/ls
/bin/ls: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=15dfff3239aa7c3b16a71e6b2e3b6e4009dab998, for GNU/Linux 3.2.0, stripped`

### hexdump
Display file contents in ASCII, decimal, hexadecimal, or octal.

### strings
Print the strings of printable characters in files.

### ldd
Print shared object dependencies.<br>
`$ ldd /bin/ls`
        `linux-vdso.so.1 (0x00007fffbf9d8000)`
        `libselinux.so.1 => /lib/x86_64-linux-gnu/libselinux.so.1 (0x00007ff23a434000)`
        `libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007ff23a24c000)`
        `libpcre2-8.so.0 => /lib/x86_64-linux-gnu/libpcre2-8.so.0 (0x00007ff23a1ac000)`
        `/lib64/ld-linux-x86-64.so.2 (0x00007ff23a4a4000)`

### readelf
Display information about ELF files.
1. find library dependencies of a binary file:<br>
`$ readelf -d binary_file | grep NEEDED`
 `0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]`

### objdump
Display information from an object file.
1. find the offset of the libc function printf:<br>
`$ objdump -tT /usr/lib/x86_64-linux-gnu/libc-2.31.so | grep "printf"`</b>

2. find library dependencies of a binary file:<br>
`$ objdump -p binary_file | grep NEEDED `
  `NEEDED               libc.so.6`

### nm
 List symbols from object files.

### ltrace
A library call tracer.

### strace
Trace system calls and signals.

### gdb

### radare2

### pwntools

    from pwn import *
    r = process("./file") # load target file tto run local
    gdb.attach

    r = remote("123.123.123.123",123) # connect to server with ip and port

    payload = "this is payload"

    # use to send payload
    r.sendline(payload)
    r.sendlineafter("abc",payload)

    # do until receive needed data
    r.recv()
    r.recvuntil("abc")

    r.interactive() # active shell

### Dangerous C functions
1. strcpy (does not specify a maximum length while copying)
2. strncpy
3. strcat
4. printf
5. sprint (format string vulnerability)
6. scanf
7. fgets
8. gets
9. getws
10. memcpy
11. memmove