#Future Improvements

## Schema, String and Boxes Deduplication
Caches are used to remove duplicate versions of strings, boxed value-types and subschemas.

## Eliminating Arrays
A future implementation of Subschema may ditch arrays for more performance by having derived classes with a variable number of data fields. Arrays add an overhead of five quadwords (5*8=40 bytes), that could be eliminated by making this change. 

These quadwords are taken by:

1. Owner data: Slot to hold a reference to an array in parent Subschema
2. Header data: Virtual table pointer
3. Header data: Object header / sync block
4. Instance data: Array length information
5. Instance data: Array type information