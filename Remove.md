This is a transform tool which removes a field from the working frame. Although it is possible to ignore the field in other ways, this simple transform can keep configurations simple.

The minimum configuration for a Remove transform is the name of the field to remove:
```
"Remove": { "Name": "password" },
```
In the above the `password` field is removed from the working frame.

All transforms support boolean [[Expressions|expressions]] which dictate if they run or not.