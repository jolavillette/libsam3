CFLAGS := -Wall -g -O2 -std=gnu99

LIBSAM3A := ../../src/libsam3a/libsam3a.o

all: clean examples

examples: test00 test_sc test_ss

test00:
	${CC} ${CFLAGS} test00.c -o test00 ${LIBSAM3A}

test_sc:
	${CC} ${CFLAGS} test_sc.c -o test_sc ${LIBSAM3A}

test_ss:
	${CC} ${CFLAGS} test_ss.c -o test_ss ${LIBSAM3A}

clean:
	rm -f test00 test_sc test_ss streams.key
