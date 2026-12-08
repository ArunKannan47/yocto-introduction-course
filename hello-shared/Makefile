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
