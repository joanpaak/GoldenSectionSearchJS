# Simple golden section search in JavaScript

This file includes the function goldenSectionSearch that takes three arguments: function to be minimized, minimum value of the search area, maximum value of the search area and optional options object.

The options object can have these properties: maxNIter, absTol, relTol.

The function returns an object with properties objective, mininum, x1, x4 and code. If code is 0 then search terminated when reaching absolute or relative tolerance, x1 and x4 are the edges of the final itereation, minimum is computed at their midpoint.
