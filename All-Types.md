## Primitive LUA Types
```lua
string = "string"
number = 123
boolean = true
table = {}
```
  
## Computer Classes Types
```lua
ComputerAddon = require("Computer/ComputerAddon")
ComputerEvent = require("Computer/ComputerEvent")

BaseDrive = require("Computer/Classes/BaseDrive")
BaseHardware = require("Computer/Classes/BaseHardware")
BaseMedium = require("Computer/Classes/BaseMedium")
BiosSetting = require("Computer/Classes/BiosSetting")
Computer = require("Computer/Classes/Computer")

File = require("Computer/Classes/File")
Game = require("Computer/Classes/Game")
Software = require("Computer/Classes/Software")

Disc = require("Computer/Classes/Mediums/Disc")
Disc_Game = require("Computer/Classes/Mediums/Disc_Game")
Disc_Learning = require("Computer/Classes/Mediums/Disc_Learning")
Disc_Retail = require("Computer/Classes/Mediums/Disc_Retail")
Disc_Software = require("Computer/Classes/Mediums/Disc_Software")

Floppy = require("Computer/Classes/Mediums/Floppy")
Floppy_Game = require("Computer/Classes/Mediums/Floppy_Game")
Floppy_Learning = require("Computer/Classes/Mediums/Floppy_Learning")
Floppy_Software = require("Computer/Classes/Mediums/Floppy_Software")

Discdrive = require("Computer/Classes/Drives/Discdrive")
Floppydrive = require("Computer/Classes/Drives/Floppydrive")
Harddrive = require("Computer/Classes/Drives/Harddrive")

GraphicCard = require("Computer/Classes/Hardwares/GraphicCard")
NetworkCard = require("Computer/Classes/Hardwares/NetworkCard")
PowerSupply = require("Computer/Classes/Hardwares/PowerSupply")
Processor = require("Computer/Classes/Hardwares/Processor")
SoundCard = require("Computer/Classes/Hardwares/SoundCard")
```