This package includes some tools for parsing and generating J1939 diagnostic messages (e.g. DM1, DM2, DM12).

# J1939.DiagnosticMessage Class
DiagnosticMessage stores lamp codes (2 bytes) and Diagnostic Trouble Codes (n*4 bytes), and can be used to either parse diagnostic messages you've received or to generate diagnostic messages to transmit.

## DiagnosticMessage Properties
Diagnostic Message properties are accessed directly. Modifying one property will automatically modify the others.
### `DiagnosticMessage.data`
- J1939 message data (type: `bytes`)
- Doesn't include PGN, etc - only message data
- First 2 bytes hold lamp codes
- Subsequent n*4 bytes hold DTCs
### `DiagnosticMessage.lamps`
- Contains lamp codes (2 bytes) (type: `bytes`)
- Byte 0 = MIL, RSL, AWL, and PL lamp codes (3 bits each)
- Bytes 1 = proprietary
### `DiagnosticMessage.codes`
- Contains list of DTC objects (type: `list[DTC]`)
- Iterating over DiagnosticMessage will iterate over `codes`

## DiagnosticMessage Methods
### `DiagnosticMessage.to_dtcs`
Parses given J1939 message data (type:`bytes`) into a list of DTCs (diagnostic trouble codes) (type: `list[DTC]`). This is a static method, so you don't need to initialize a DiagnosticMessage class to use it.
- param `data` (`bytes`): J1939 message data
- returns list of DTCs parsed from message data (`list[DTC]`)

DiagnosticMessage uses this method to generate its `codes` property. Therefore, the following two lines will result in equivalent values for `dtc_list`:
```python
dtc_list = DiagnosticMessage.to_dtcs(j1939_msg_data)
dtc_list = DiagnosticMessage(j1939_msg_data).codes
```
### `DiagnosticMessage.num_dtcs`
TODO

### `DiagnosticMessage.mil`
TODO

### `DiagnosticMessage.rsl`
TODO

### `DiagnosticMessage.awl`
TODO

### `DiagnosticMessage.pl`
TODO

## DiagnosticMessage Magic Methods
TODO
### `DiagnosticMessage.__getitem__`
TODO
### `DiagnosticMessage.__setitem__`
TODO
### `DiagnosticMessage.__iadd__`
TODO
### `DiagnosticMessage.__bytes__`
TODO
### `DiagnosticMessage.__int__`
TODO
### `DiagnosticMessage.__str__`
TODO
### `DiagnosticMessage.__len__`
TODO
### `DiagnosticMessage.__bool__`
TODO
### `DiagnosticMessage.__eq__`
TODO

## DiagnosticMessage Examples
### Initializing DiagnosticMessage
```python
#TODO
```
### Reading Diagnostic Trouble Codes
```python
#TODO
```
### Reading Lamp Codes
```python
#TODO
```
### Generating Diagnostic Messages
```python
#TODO
```
### Minimal Working Example
```python
# Setup for minimal working example
from RP1210 import RP1210Client
from RP1210.J1939 import J1939Message, DiagnosticMessage, DTC

VENDOR = "NULN2R32" # Nexiq USB-Link 2
DEVICE = 1          # this vendor/device combo will only work with USB-Link 2

# Set up client
client = RP1210Client()
client.setVendor(VENDOR)
client.setDevice(DEVICE)
client.connect()

while True:
   # Receive data
   data_bytes = client.rx()
   j1939_msg = J1939Message(data_bytes)

   # Process DM1s
   if j1939_msg.isDM1():
      # init DiagnosticMessage
      dm1_msg = DiagnosticMessage(j1939_msg)  # init with J1939Message
      dm1_msg = DiagnosticMessage(data_bytes) # OR init with data directly from ReadMessage
   
      # access properties
      dtc_list   = dm1_msg.codes # type: list[DTC] (n*4 bytes)
      lamp_codes = dm1_msg.lamps # type: bytes (2 bytes)
      dm1_data   = dm1_msg.data  # type: bytes (2 bytes + n*4 bytes)

      # iterating over DiagnosticMessage will iterate over its DTCs (see J1939.DTC)
      for dtc in dm1_msg:
         print(f"SPN: {dtc.spn} FMI: {dtc.fmi} OC: {dtc.oc}")

      # functions for parsing lamp codes
      if dm1_msg.mil(): # 3-bit code
         print("Malfunction Indicator Lamp on!")
      if dm1_msg.rsl(): # 3-bit code
         print("Red Stop Lamp on!")
      if dm1_msg.awl(): # 3-bit code
         print("Amber Warning Lamp on!")
      if dm1_msg.pl(): # 3-bit code
         print("Protection Lamp on!")
```

# J1939.DTC Class
TODO