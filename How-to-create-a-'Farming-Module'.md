Creating 'Farming Modules' is quite easy, but takes a lot of time based on how complex is the action.All the modules have a proper form that lets them operate right. 

The documentation for the Framework modules can be found [here](http://ddtankfarmingbot.readthedocs.io/en/latest/index.html)

## How is this repository designed?
The tree of the repository is the following:

- Main Package
  - __init__ 
  - Main
  - Util
  - Logic
  - Imging
  - Globals
  - Exceptions 
  - Clicking
  - Modules
    - __init__  
    - TreasureFarm
    - TreasureMap
    - WealthTree
  - Images

In the global package, there are modules that provide the framework for the 'Farming Modules', also it runs the modules.

## Files
The module tree should look like this: 
- ModuleName 
  - Images (Not required but, if the module uses image detection - the images should be inside this folder)
    - img1.png
    - img2.png
  - ModuleName.py
  - __init__.py

The ModuleName should be a valid file name and should have no spaces.It should match between the directory name , and the file name.

## Inside ModuleName.py
The ModuleName.py should contain a class that exstands the FarmAction , and follow this guidelines : 
```python
# python imports
import logging
from time import sleep

# Framework imports 
from Ddtank_farm_bot import Imaging

# Constants 
PATH = 'Modules/ModuleName/Images/' # this is the format to access the images of the module 

class TreasureFarm(FarmAction):
     def __init__(self):
        self.log = logging.getLogger(__name__) # Access the logger 

    def is_available(self):
        pass

    def run(self):
        pass

```

 The `is_available` should check weather the 'Farming Action' can be run , right now , and the `run` should run the action itself.

## Procedure
As of right now , the `is_available` , comes before the run and it looks like this:

```python
if module.is_available():
    time.sleep(1)
    module.run()
```

if the `module.is_available()` returns false -> the state of the game should be as it was before the action was called - typically at spawn point , with all menus not open.
But if it does return true ,you can keep the menus where there are , and close them when the `run` function finishes 
** This is your job to return the state of the game to the default one **

## Logging
Logging is very important with the tool , as it provides crucial information for debugging.  
This is the basic rules you should follow :
- Debug - print almost everything you do , should give all the information
- Info - This is information that the user should know , usually should be when an important action is being executed - e.g. throwing a dice , or harvesting the farm.
- Error - This should be written when your module ran into a problem , any exception on the module level shouldn't hurt the application , and should be handled.

## Framework functions
The framework is very rich in helper methods and useful utilities you should use, and some provide convenient wrappers for common functions such as image recognition and so forth.  

## Is my form ok ?
The main program checks for most of the common problems , and if there are found any they will be printed to the log.

## How to add them to the main github page ?
Add a pull requests with your module , i will review it and if it's all good i will merge it.

