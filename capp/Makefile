CC=gcc
CFLAGS=-O2 -Wall -Wextra -std=c11
all: main
main: main.o
	$(CC) $(CFLAGS) -o $@ $^
main.o: main.c
	$(CC) $(CFLAGS) -c $<
clean:
	rm -f main main.o
