# Introduction
Modules are a [User Interface](https://github.com/jamisonderek/flipper-zero-tutorials/wiki/User-Interface#modules) concept, but the topic is so big I decided to make a separate page for them.  The code for all of the modules is found in the applications/services/gui/modules folder in the firmware. 

Modules are views that you can configure with specific data, then leverage the view in your own application.  All modules expose _alloc, _free and _get_view methods.  Many modules also expose methods to configure the module and to set additional callbacks needed by the module (like result_callback, validator_callback, etc.)  

For a list of all of the modules available in applications/services/gui, please see [A Visual Guide to Flipper Zero GUI Components](https://brodan.biz/blog/a-visual-guide-to-flipper-zero-gui-components/) over on brodan.biz/blog.

Lots of information we can add about Widget. I wonder if Instantiator has anything written already?

# TODO - Write about each module
