# Cross-Compilation of a Shared Library for ARM64 (AArch64)

## 1. Install Required Packages

```bash
sudo apt install gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu make file
```

## 2. Configure Cross-Compiler

```bash
export CROSS_COMPILE=aarch64-linux-gnu-     # or aarch64-linux-
${CROSS_COMPILE}gcc --version
```

Output:

```text
aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

Verify tool versions:

```bash
${CROSS_COMPILE}readelf --version | head -1
file --version | head -1
make --version | head -1
```

Output:

```text
GNU readelf (GNU Binutils for Ubuntu) 2.42
file-5.45
GNU Make 4.3
```

## 3. Create Project Directory and Source Files

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
mkdir -p ~/hello-shared && cd ~/hello-shared
```

### 3.1 Create message.h

```bash
cat > message.h << 'EOF'
#ifndef MESSAGE_H
#define MESSAGE_H

void print_message(void);

#endif
EOF
```

### 3.2 Create message.c

```bash
cat > message.c << 'EOF'
#include <stdio.h>
#include "message.h"

void print_message(void)
{
    printf("Hello from a shared library!\n");
}
EOF
```

### 3.3 Create main.c

```bash
cat > main.c << 'EOF'
#include "message.h"

int main(void)
{
    print_message();
    return 0;
}
EOF
```

### 3.4 Verify Source Files

```bash
ls
```

Output:

```text
main.c  message.c  message.h
```

View `main.c`:

```bash
cat main.c
```

```c
#include "message.h"

int main(void)
{
    print_message();
    return 0;
}
```

View `message.c`:

```bash
cat message.c
```

```c
#include <stdio.h>
#include "message.h"

void print_message(void)
{
    printf("Hello from a shared library!\n");
}
```

View `message.h`:

```bash
cat message.h
```

```c
#ifndef MESSAGE_H
#define MESSAGE_H

void print_message(void);

#endif
```

## 4. Create Makefile

```bash
export CROSS_COMPILE=aarch64-linux-gnu-     # or aarch64-linux-
${CROSS_COMPILE}gcc --version
```

Output:

```text
aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```

Create the Makefile:

```bash
nano Makefile
```

Makefile contents:

```makefile
# Toolchain prefix, e.g. aarch64-linux-gnu- or aarch64-linux-
CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

CFLAGS  ?= -Wall -Wextra -O2
LDFLAGS ?=

LIB_NAME := message
LIB      := lib$(LIB_NAME).so
APP      := hello

.PHONY: all clean

all: $(APP) $(LIB)

# 1. Compile library source as position-independent code
message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c message.c -o message.o

# 2. Link the object into a shared library
$(LIB): message.o
	$(CC) -shared -o $(LIB) message.o

# 3. Compile the application
main.o: main.c message.h
	$(CC) $(CFLAGS) -c main.c -o main.o

# 4. Link the application against the library by name
$(APP): main.o $(LIB)
	$(CC) $(LDFLAGS) -o $(APP) main.o -L. -l$(LIB_NAME) -Wl,-rpath,'$$ORIGIN'

clean:
	rm -f $(APP) $(LIB) main.o message.o
```

## 5. Verify Makefile TAB Indentation

```bash
make clean
```

```bash
cat -A Makefile | grep -E '^\^I'
```

Output:

```text
^I$(CC) $(CFLAGS) -fPIC -c message.c -o message.o$
^I$(CC) -shared -o $(LIB) message.o$
^I$(CC) $(CFLAGS) -c main.c -o main.o$
^I$(CC) $(LDFLAGS) -o $(APP) main.o -L. -l$(LIB_NAME) -Wl,-rpath,'$$ORIGIN'$
^Irm -f $(APP) $(LIB) main.o message.o$
```

## 6. Build the Application

```bash
make
```

Output:

```text
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -c main.c -o main.o
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -fPIC -c message.c -o message.o
aarch64-linux-gnu-gcc -shared -o libmessage.so message.o
aarch64-linux-gnu-gcc  -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN'
```

## 7. Verify Binary Architecture

```bash
file hello libmessage.so
```

Output:

```text
hello:         ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=78669a952591fceff2f22df00533cbf8b51eba86, for GNU/Linux 3.7.0, not stripped

libmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[sha1]=efc5a71f99c241c2823f401eebfbc26eb750ee9d, not stripped
```

## 8. Runtime Loader Choice

`hello` records `NEEDED libmessage.so`. At run time the dynamic loader searches the `RUNPATH` stored in `hello`, which is `$ORIGIN` (set at link time with `-Wl,-rpath,'$ORIGIN'`). The loader expands `$ORIGIN` to the directory containing `hello`, so `libmessage.so` is found whenever the two files are in the same directory, on any machine, with no absolute host path and no `LD_LIBRARY_PATH`.

Chosen over `LD_LIBRARY_PATH` because the setting is stored in the binary and does not depend on each user's shell environment.

Verified with:

```bash
${CROSS_COMPILE}readelf -d hello | grep -E 'NEEDED|RUNPATH|RPATH'
```

Output:

```text
0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
```

### 8.1 Inspect Complete Dynamic Section

```bash
${CROSS_COMPILE}readelf -d hello
```

Output:

```text
Dynamic section at offset 0xfd80 contains 29 entries:
 Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
 0x000000000000000c (INIT)               0x5d8
 0x000000000000000d (FINI)               0x7d8
 0x0000000000000019 (INIT_ARRAY)         0x1fd70
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x1fd78
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x000000006ffffef5 (GNU_HASH)           0x298
 0x0000000000000005 (STRTAB)             0x3a8
 0x0000000000000006 (SYMTAB)             0x2b8
 0x000000000000000a (STRSZ)              177 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000015 (DEBUG)              0x0
 0x0000000000000003 (PLTGOT)             0x1ff90
 0x0000000000000002 (PLTRELSZ)           120 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x560
 0x0000000000000007 (RELA)               0x4a0
 0x0000000000000008 (RELASZ)             192 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
 0x000000006ffffffe (VERNEED)             0x470
 0x000000006fffffff (VERNEEDNUM)          1
 0x000000006ffffff0 (VERSYM)              0x45a
 0x000000006ffffff9 (RELACOUNT)           4
 0x0000000000000000 (NULL)                0x0
```

## 9. Print Message Symbol Verification

Print message undefined in `hello` and defined in `libmessage.so`.

```bash
${CROSS_COMPILE}readelf -W --dyn-syms hello | grep print_message
```

Output:

```text
6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
```

```bash
${CROSS_COMPILE}readelf -W --dyn-syms libmessage.so | grep print_message
```

Output:

```text
8: 00000000000005f0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

## 10. libc Supplies Output Routine Used by message.c

```bash
${CROSS_COMPILE}readelf -W --dyn-syms libmessage.so | grep -E 'puts|printf'
```

Output:

```text
6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
```

## 11. Build Log Verification

If your toolchain is not already on PATH, export its bin directory here too.

```bash
{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log

build_status=${PIPESTATUS[0]}

printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

Output:

```text
CROSS_COMPILE=aarch64-linux-gnu-
aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.1) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

rm -f hello libmessage.so main.o message.o
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -c main.c -o main.o
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -fPIC -c message.c -o message.o
aarch64-linux-gnu-gcc -shared -o libmessage.so message.o
aarch64-linux-gnu-gcc  -o hello main.o -L. -lmessage -Wl,-rpath,'$ORIGIN'
Build exit status: 0
```
