The interaction with the hardware and platform resources is abstracted from the core library by the definition of a platform abstraction interface. 

For such a simple sensor, the platform resources that need to be provided are:

* **GPIO**. Digital input and output ports.
* **Timer**. A timer for speed calculation related functionlities. 

The PAL interfaces are implemented as C++ pure virtual classes.

### GPIO PAL API

### Timer PAL API