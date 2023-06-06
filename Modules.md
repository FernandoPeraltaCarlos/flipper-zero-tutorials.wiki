# Introduction
Modules are a [User Interface](https://github.com/jamisonderek/flipper-zero-tutorials/wiki/User-Interface#modules) concept, but the topic is so big I decided to make a separate page for them.  The code for all of the modules is found in the applications/services/gui/modules folder in the firmware. 

Modules are views that you can configure with specific data, then leverage the view in your own application.  All modules expose _alloc, _free and _get_view methods.  Many modules also expose methods to configure the module and to set additional callbacks needed by the module (like result_callback, validator_callback, etc.)  

For a list of all of the modules available in applications/services/gui, please see [A Visual Guide to Flipper Zero GUI Components](https://brodan.biz/blog/a-visual-guide-to-flipper-zero-gui-components/) over on brodan.biz/blog.

Lots of information we can add about Widget. I wonder if Instantiator has anything written already?

# TODO - Write about each module

# Text Input
![text-input](https://github.com/jamisonderek/flipper-zero-tutorials/assets/7028096/a37a36c7-53cf-430f-aff3-95f4d74140a4)

## text_input_alloc
Returns a TextInput object & allocates resources (such as model and timer).

## text_input_reset
Clears the buffers, cursors and header text that is associated with the TextInput.  This is already called for your during ``text_input_alloc``.

## text_input_set_header_text
Sets the header text (prompt at the top of input).  

## text_input_set_validator
![text-input-validation-error](https://github.com/jamisonderek/flipper-zero-tutorials/assets/7028096/ccb4fb21-92c2-499d-b1cf-e329e869b9fb)
When ENTER is pressed on the keyboard, if a validator is set it will invoke the validation callback to confirm the entry is valid.  The callback returns true if the entry is valid, and false if it is invalid. ``text_input_set_validator`` sets the ``TextInputValidatorCallback`` and context parameter to pass to the validation callback.  The TextInputValidator takes three parameters.  The first parameter (const char* text) is the text to validate. The second parameter is a FuriString* with the error message to display.  The third parameter is the context that was originally passed to ``text_input_set_validator``.  NOTE: The validation message does not automatically wrap, so you need to test your message to ensure it fits properly (use \n for forced line breaks).

## text_input_set_result_callback
Sets the result callback that gets invoked when the user presses ENTER on the keyboard and validation passed (or no validator was present).

## text_input_get_view
Returns the View associated with a TextInput.

## text_input_free
Frees all resources allocated by text_input_alloc, including the timer resource.