## PKs

* ``-1`` is used to represent ``None`` for ``Activity.category``
* PKs are assumed to be positive (include ``0``?) integers

## "unsorted_localized"
Used in:
* ``hamster.storage.db.__get_activities_by_name``

Is used on the db level (via ``coalesce``) to provide a default category name for instances that otherwise would return ``null``.
We will opt to return the unbiased db results and leave it up to the client to handle those entries and figure out a appropriate way to handle those entities with ``category=None``.