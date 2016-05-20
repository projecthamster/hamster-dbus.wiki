## Methods of Interest
* ``GetActivityByName``
* ``db.__add_fact``

## Affected objects
* ``Activity``

## Temporary
It seems that *create* and *update* methods often provide a ``temporary`` kwarg that governs if the *resurrect* mechanic is to be triggered.

Examples:
* ``db.__add_fact``