

This project implements a fixed-size Ring Buffer (Circular Buffer) in C for efficient producer-consumer communication. The implementation supports byte-wise data storage and retrieval using FIFO (First-In-First-Out) principles and demonstrates buffer wrap-around behavior commonly used in embedded systems such as UART receive buffers.

## Features

* Ring buffer capacity of 8 bytes
* FIFO data handling
* Buffer initialization
* Write operation with overflow protection
* Read operation with underflow protection
* Buffer full and empty detection
* Current data count tracking
* Wrap-around support using circular indexing
* Bonus optimization using bitwise AND for index wrapping

## Module Description

### ringbuf.c

Implements a circular buffer for `uint8_t` data with the following APIs:

* Initialize buffer
* Write a byte to buffer
* Read a byte from buffer
* Check if buffer is full
* Check if buffer is empty
* Get current buffer count

## Build Instructions

Compile:

```bash
gcc -Wall -std=c99 ringbuf.c -o ringbuf
```

Run:

```bash
./ringbuf
```

## Expected Functionality

The program demonstrates:

1. Writing 8 bytes into the buffer.
2. Detecting buffer full condition.
3. Preventing overflow writes.
4. Reading bytes in FIFO order.
5. Reusing freed buffer slots through wrap-around.
6. Detecting buffer empty condition.
7. Preventing invalid reads from an empty buffer.

## Author

*Hepsiba*

Embedded Software Engineer | Embedded C | Linux | Device Drivers

## Repository Structure

```
EmbedKit_Naveena/
│
├── ringbuf.c
├── README.md
```
