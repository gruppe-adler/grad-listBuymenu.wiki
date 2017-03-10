## Dependencies
* [CBA_A3](https://github.com/CBATeam/CBA_A3)
* [ACE3](https://github.com/acemod/ACE3)

## Manually
1. Create a folder in your mission root folder and name it `modules`. Then create one inside there and call it `grad-listbuymenu`.
2. Download the contents of this repository ( there's a download link at the side ) and put it into the directory you just created.
3. Append the following lines of code to the `description.ext`:

```sqf
#include "modules\grad-listBuymenu\grad_listBuymenu.hpp"

class CfgFunctions {
    #include "modules\grad-listBuymenu\cfgFunctions.hpp"
};
```

## Via `npm`
_for details about what npm is and how to use it, look it up on [npmjs.com](https://www.npmjs.com/)_

1. Install package `grad-listbuymenu` : `npm install --save grad-listbuymenu`
2. Append the following lines of code to the `description.ext`:

```sqf
#define MODULES_DIRECTORY node_modules
#include "node_modules\grad-listBuymenu\grad_listBuymenu.hpp"

class CfgFunctions {
    #include "node_modules\grad-listBuymenu\cfgFunctions.hpp"
};
```

## Next page
Now that we are done installing, let's take a look at how to configure it.

[![](http://i.imgur.com/G0ZmvsF.png)](Configuration)
