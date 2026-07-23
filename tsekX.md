Welcome to the tsekX wiki! TsekX is an open-source, cross-platform library for windowing, graphics and low-level development. It relies on minimal external libraries, and is mainly meant as a learning and hobby project for personal use. But if you want to use it, feel free! 

I use this Wiki page as documentation. This project is split into different "letter domains", each responsible for something different.

# Letter Domains

## [tsekI](tsekI)
Tsek Interface - Defines a platform-agnostic interface for OS-specific operations such as getting input, managing windows, loading OpenGL and basic networking. TsekI defines the interface, detects the platform and defers implementation to one of 2 (MacOS in progress) platform-specific letters:

### [tsekW](tsekW)
Implements the tsekI interface in windows.

### [tsekL](tsekL)
Implements the tsekI interface in linux.

Uses the only 2 unavoidable external libraries - GLAD for loading OpenGL, and OpenSSL/SChannel for TLS (both of which are included in their respective OSs by default, so still barely a requirement).

## [tsekG](tsekG)
Tsek Graphics - A basic OpenGL wrapper, drastically simplifying buffer loading, texture and uniform creating, and shader compilation.

## [tsekM](tsekM)
Tsek Mathematics - A linear algebra library, focused on the CPU requirements for 3D graphics.

## [tsekF](tsekF)
Tsek Files - Responsible for opening, reading, and parsing files - such as bitmaps or .obj files.
