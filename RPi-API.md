:warning: **This section is work in progress and the described platform is not yet available in the master branch.** :warning:

### Basic API usage:

#### Include the hall switch library
```
#include "hall-switch-rpi.hpp"
```

#### Create an object from the `HallSwitchRpi` class
```
HallSwitchRpi    hs( TLE4964_3M_S2Go_Rpi_Adapter_Slot_1 );
```

When using the Shield2Go adapter for Raspberry Pi, the argument of the constructor is
```
TLE4964_3M_S2Go_Rpi_Adapter_Slot_<adapter slot number>
```

#### Initalize the hall switch
```
hs.init();
```

#### Update the hall switch status
```
hs.updateBField();
```

#### Get the status of the hall switch at last update
```
hs.getBField();
```

Find the complete documentation for each of the Raspberry Pi functions and rest of the library code structures in the [Raspberry Pi API](https://infineon.github.io/hall-switch/db/d65/group__hsrpi.html) Doxygen docs section.