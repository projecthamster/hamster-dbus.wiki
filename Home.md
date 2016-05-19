Welcome to the hamster-dbus wiki!


## API comments

### PKs

* ``-1`` is used to represent ``None`` for ``Activity.category``
* PKs are assumed to be positive (include ``0``?) integers

### Specific methods

#### GetActivityByName
Regarding legacy implementation: why 'preferably delted'? Each name/category
combination is unique isn't it? As such there should be no two instance
where one is deleted and one not.

