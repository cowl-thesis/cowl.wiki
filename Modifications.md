Document which outlines the changed performed in order to implement COWL. Will use this as reference and to get input on best practice.

# Base 
Located in `dom/base` dir.

### Label
Represents the Label interface.

### Privilege
Represents the Privilege interface.

### COWL
Represents the COWL interface.

### COWLParser 
Used for parsing principals e.g. `new Label('http://alice.com')`. Support for http://w3c.github.io/webappsec-cowl/#principal. Also used for parsing `Sec-COWL` HTTP headers.

# Internal confinement
Checks to prevent information leaking from a confined context.

## PostMessage
Placed a check in PostMessageEvent to drop silently.

# External confinement
Checks to make sure that data is not leaked to arbitrary server/remote origins. Also to make sure that we handled Sec-COWL headers. 
These checks are quite sprinkled.