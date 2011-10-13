[[conyard.png|float=right|align=right]]

# Conyard

Previously I have used absolutely evil C Preprocessor macros to generate code; this is a new experiment in using Ruby to generate such code. The idea is that this project can generate mostly-filled out code for you to use.

## Recipes

* [[vector]] A simple C vector generator. The limiting factor of a C vector is that it can have only one type. Unless you want to typecast around `void*` a whole bunch, you'll love this implementation. It's really cut-down and only has that which it absolutely needs. Furthermore, it's actually relatively easy to understand, so you will be able to add more functionality if you need it.