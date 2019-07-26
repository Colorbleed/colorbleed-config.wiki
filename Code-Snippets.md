## Interacting with Avalon database

The avalon database uses MongoDB. In Avalon's python api it exposes a thin wrapper around [`pymongo`](https://api.mongodb.com/python/current/) through [`avalon.io`](https://github.com/getavalon/core/blob/master/avalon/io.py). Here are some example code snippets of how you could interact with the database.

#### Search asset by name with regex

Pymongo supports [searching by regex and even allows to send a `re.compile` returned object as the value](https://stackoverflow.com/questions/45524740/querying-like-in-pymongo/45524763#45524763) for a query directly.

```python
import avalon.io as io
import re

# Compile a regex pattern
pattern = re.compile("character_.*")

# Search in avalon database by pattern
for asset in io.find({"name": pattern, "type": "asset"}):
    print(asset)
```

#### List all distinct values for a specific key

Using MongoDB it's trivial to list the unique set of values for a specific key using `distinct`.

```python
import avalon.io as io

# Get all families that are stored in all versions in version["data"]["families"]
families = io.distinct("data.families", {"type": "version"})
```