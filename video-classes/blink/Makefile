MCU = atmega328p
CC = avr-gcc
CFLAGS = -mmcu=$(MCU) -Os

SRC = src/main.c
TARGET = main

all:
	$(CC) $(CFLAGS) -o build/$(TARGET).elf $(SRC)
	avr-objcopy -O ihex build/$(TARGET).elf build/$(TARGET).hex

clean:
	rm -f build/*.elf build/*.hex