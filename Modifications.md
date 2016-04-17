Document which outlines the changed performed in order to implement COWL. Will use this as reference and to get input on best practice.

# Base 
Located in `dom/base` dir.

### Label
Represents the Label interface.

### Privilege
Represents the Privilege interface.

### COWL
Represents the COWL interface.

### XPCCOWL
Central place for checks etc.

### COWLParser 
Used for parsing principals e.g. `new Label('http://alice.com')`. Support for http://w3c.github.io/webappsec-cowl/#principal. Also used for parsing `Sec-COWL` HTTP headers.

# Internal confinement
Checks to prevent information leaking from a confined context.

## Sandbox flags
Set from XPCCOWL.

- Document.domain flag.
- Sandboxed navigation browsing context flag.
- Sandboxed origin browsing context flag.

## PostMessage
Placed a check in PostMessageEvent to drop silently.

# External confinement
Checks to make sure that data is not leaked to arbitrary server/remote origins. Also to make sure that we handled Sec-COWL headers. 
These checks are quite sprinkled.

# Open questions 

COWL contexts labels are placed on the compartment right now. An idea would be the place them on the Principal instead, as done with CSP. In general we seem to have better access to the principal than to the compartment throughout the codebase. Need to investigate when the Principal is shared between compartments.
