= Multiboot =

All modern boot loaders and [[QEMU]] with it's <code>-kernel</code> option supports [[Multiboot]] specification: you must compile OS kernel into ELF format, add special header, and any loader/[[QEMU]]/[[bochs]] will load your kernel without any questions, and also give you some information about system you run (RAM size,...).
