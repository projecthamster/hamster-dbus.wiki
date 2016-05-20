## GetActivityByName
Regarding legacy implementation: why 'preferably delted'? Each name/category
combination is unique isn't it? As such there should be no two instance
where one is deleted and one not.

### GetFact
* The way fact.delta is implemented seem broken. We do not actually compute the delta but just instantiate ``datetime.timedelta()``.
* It is worth noting that whilst ``db.__get_fact`` returns a ``category.id``
  and even provides a default value in case ``category=None`` none of this
  is relevant for this method as this information gets lost upon conversion
  into a ``DBusFact`` which simply does not include ``category.pk`` info.

### GetFacts
* From ``hamster.client.get_facts``:
  * Returns facts for the time span matching the optional filter criteria.
  * In search terms comma (``,``) translates to boolean OR and space (`` ``) to boolean AND.
  * Filter is applied to tags, categories, activity names and description


### AddFact
* Takes a ``temporary`` kwarg, that is never actually used in the legacy method.
  * To make matters worse, ``AddFact`` does call ``storage.add_fact`` without passing its own ``temporary`` kwarg.
  ``storage.add_fact`` however will now use its default value for ``temporary=False`` to still trigger any existing 
   temporary-mechanic in ``db.__add_fact``.

