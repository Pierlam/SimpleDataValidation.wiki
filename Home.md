Welcome to the SimpleDataValidation wiki!

List of available direct validation functions.

-**True**
Check that the value is True.

Format:

```
V.True(string fieldName, bool value);
```

Samples:
```
string errMsg;
errMsg = V.True("field", 10==10);
// ok, errMsg is empty.

bool a=true;
bool b=false;
errMsg = V.True("field", a==b);
// errMsg: The value should be true.

```
