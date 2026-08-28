CC=gcc
CFLAGS= -Wall -DBSD -DNDEBUG

all: flip flip.man getopt

getopt: getopt.c flip.h
	$(CC) $(CFLAGS) -o getopt getopt.c

flip: flip.c flip.h getopt.c
	$(CC) $(CFLAGS) -o flip flip.c getopt.c

flip.man: 
	nroff -man flip.1 > flip.man

clean:
	rm -rf *.o flip flip.man
