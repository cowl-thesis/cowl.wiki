Outline of the modifications performed.

# Base 
Located in `dom/base` dir.

### Label

### Privilege

### COWL

### COWLParser 
Used for parsing principals e.g. `new Label('http://alice.com')`. Support for http://w3c.github.io/webappsec-cowl/#principal. Also used for parsing `Sec-COWL` HTTP headers.

# Internal confinement

## PostMessage

Placed a check in PostMessageEvent to drop silently.


# External confinement