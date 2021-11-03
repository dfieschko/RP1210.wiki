This page covers all of the functions and classes in RP1210C.py, which can be accessed directly through the RP1210 package.

```python3
from RP1210 import RP1210Config, RP1210API
```

# Functions
## getAPINames()
Reads RP121032.ini in the Windows System directory, and returns a list of the API names installed in the system.
* You can provide your own path to RP121032.ini, or let it find it on its own.
* Returns empty list [] if RP121032.ini isn't found or couldn't be parsed.

Example code:
```python
import RP1210
api_names = RP1210.getAPINames()
print(api_names)
```
Example output for the above code:
```python
>>> ["NULN2R32", "DLAUSB32", "CMNSI632"]
```

## translateErrorCode()
Translates an error code from an RP1210 API function into its corresponding mnemomic.
* Matches clientID with error string in RP1210_ERRORS.   
* NO_ERRORS has been expanded to cover clientID = 0 to 127.   
* If there is no match, returns the clientID as str.

Example code:
```python
import RP1210
# call an api function for its error code
api = RP1210.RP1210API("NULN2R32")
clientID = api.ClientConnect(1) # connect to deviceID 1
# use translateErrorCode() to translate clientID
error_msg = RP1210.translateErrorCode(clientID)
print(error_msg)
```
Example output for the above code:
```python
ERR_HARDWARE_NOT_RESPONDING
```

## sanitize_msg_param()
'Sanitizes' (converts to bytes) a message parameter. This function is automatically called to format the inputs to many RP1210 functions.   
This function is meant for internal use in message/protocol files; it's only public because I didn't want to copy/paste it a bunch of times.   
* Defaults to big-endianness and whatever the size of param is.
* The number of bytes can be set with the num_bytes param.
* The byte order (endianness) can be set with the byteorder param.
* Ints are parsed as they are. (255, 0xFF => b'\xFF')
* Strings are parsed as base-10 numbers. ("255" => b'\xFF')
* Bytes and byte strings (b"") are left mostly untouched (num_bytes and byteorder will still apply).

# Classes
## RP1210Config
Reads & stores Vendor API information. Child of ConfigParser. Use getAPINames() to get an RP1210 API name to feed to this class.   
This class holds an instance of RP1210API for the given API name, which you can use to call RP1210 functions, e.g.:
```python
nexiq = RP1210Config("NULN2R32")
clientID = nexiq.api.ClientConnect(args)
```
This class has functions for reading EVERY SINGLE data field defined in the RP1210C standard. As such, it is embarrassingly long.

**Class functions:**

### \_\_str\_\_()
Returns a string that you'd typically put in a vendor selection box. Follows the suggested format from the RP1210C docs.
* Format: "api_name - adapter_description"
* Appends " - (drivers invalid)" if drivers failed to load.
Example:
```python
nexiq = RP1210Config("NULN2R32")
print(str(nexiq))
```
Example output:
```python
>>> NULN2R32 - NEXIQ Technologies USB-Link 2
```

### getAPI()
Returns RP1210API object that can be used to call RP1210 functions. You can also just access the api object directly.

### isValid()
Returns self.api_valid, which is set to False if config file can't be parsed or doesn't include VendorInformation.   
This is a very basic check - a return value of True does not absolutely guarantee that the driver config file is valid and correct!

### Info functions
These functions read specific fields from the API's config file. Unless otherwise specified, these functions will return empty strings/lists/etc if the field is not found.
* getName()
   * Returns 'Name' field from VendorInformation section.
   * Will return "(Vendor Name Missing)" if the 'Name' field isn't found.
* getDescription()
   * This is a copy of getName(), since I personally think the name section is more like a description.
* getAddress1()
   * Returns 'Address1' field from VendorInformation section.
* getAddress2()
   * Returns 'Address2' field from VendorInformation section.
* getState()
   * Returns 'State' field from VendorInformation section.
   

## RP1210API

## RP1210Device

## RP1210Protocol

# Constants
## RP1210_ERRORS (dict)

## RP210_COMMANDS (dict)

