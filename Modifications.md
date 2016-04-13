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

## PostMessage

Placed a check in PostMessageEvent to drop silently.


# External confinement
These checks are quite sprinkled.
