Creating 'Farming Modules' is quite easy, but takes a lot of time based on how complex is the action.All the modules have a proper form that lets them operate right. All module implement the 'FarmAction' abstract class which gives the guidelines.

## How is this repository designed?
The tree of the repository is the following:

- Main Package
  - __init__ 
  - Framework
    - Capture
    - Clicking
    - CommonItems
    - Exceptions 
    - Gloabls
    - Imging
    - Inventory
    - Items
    - Logic
    - UI
    - Util
  - Main
  - conf
  - quick_start
  - Modules <- Your Modules are contained here
    - __init__  
    - TreasureFarm
    - TreasureMap
    - WealthTree

The Framework package containes all the function you will need in order to interact with the game, and farm the certion event.

The documentation for the Framework modules can be found [here](http://ddtankfarmingbot.readthedocs.io/en/latest/index.html)


## Files
The module tree should look like this: 
- ModuleName 
  - Images (Not required but, if the module uses image detection - the images should be inside this folder)
    - img1.png
    - img2.png
  - ModuleName.py
  - __init__.py

**The ModuleName should be a valid file name and should have no spaces.It should match between the directory name , and the file name.**

## Inside ModuleName.py
The ModuleName.py should contain a class that exstands the FarmAction , and follow this guidelines : 
```python
# python imports
import logging
from time import sleep

# Framework imports 
from Framework import Imaging

class FarmActionName(FarmAction):
     def __init__(self):
        self.log = logging.getLogger(__name__) # Access the logger 

    def run(self):
        pass

    def is_available(self):
        pass

    def get_to_event(self):
        pass

    def exit_event(self):
        pass

    def after_run(self):
        pass

```

## Procedure
As of right now, if you look in the source code , this pseudo code for running the modules is 
```python
module.get_to_event()
if module.is_available():
    module.run()
module.exit_event()
module.after_run()
```

Let's break it down:
module.get_to_event() , goes to the event 
module.is_available() , checks whether the farming action is available to run.
module.run() if the module is available , we can run it (Notice we didn't leave the event screen)
module.exit_event() Afterwards, even if it wasn't available , we will exit the event and go to the default screen.
module.after_run() Anything you want to do after a run of the module.


## Logging
Logging is very important with the tool , as it provides crucial information for debugging.  
This is the basic rules you should follow :
- Debug - print almost everything you do , should give all the information
- Info - This is information that the user should know , usually should be when an important action is being executed - e.g. throwing a dice , or harvesting the farm.
- Error - This should be written when your module ran into a problem , any exception on the module level shouldn't hurt the application , and should be handled.

## Framework functions
The framework is very rich in helper methods and useful utilities you should use, and some provide convenient wrappers for common functions such as image recognition and so forth.  

## Useful notes
- If you want to access image stored on the module Images folder , Use the Util.image_path_module() , it will return the full path to the image.
- Try to be efficient, image recognition takes a bunch of time.

## Is my form ok ?
The main program checks for most of the common problems , and if there are found any they will be printed to the log.

## How to add them to the main github page ?
Add a pull requests with your module , i will review it and if it's all good i will merge it.

