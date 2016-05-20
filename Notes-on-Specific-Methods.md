## GetActivityByName
Regarding legacy implementation: why 'preferably delted'? Each name/category
combination is unique isn't it? As such there should be no two instance
where one is deleted and one not.

### GetFact
* The way fact.delta is implemented seem broken. We do not actually compute the delta but just instantiate ``datetime.timedelta()``.

### AddFact
* Takes a ``temporary`` kwarg, that is never actually used in the legacy method.