# quartz2unix - examples
 
## Work with the data_loss parameter of the Result class

```python
from cronverter import quartz2unix

result = quartz2unix.convert("42 0 16 19W 10 ? 2025")

if quartz2unix.DataLossCause.DOM_CONTAINED_W in result.data_loss:
    print(f"conversion not ok: '{result.quartz_cron}' -> '{result.unix_cron}'")
    print(f"data loss: {quartz2unix.DataLossCause.DOM_CONTAINED_W}")
else:
    print(f"conversion ok: '{result.quartz_cron}' -> '{result.unix_cron}'")
```

## Work with the settings parameter of the convert function

```python
from cronverter import quartz2unix

result = quartz2unix.convert(
    quartz_cron="42 0 16 L 10 ? 2025",
    settings={"dom_l_replacement": 30}   # Replace the special character "L" in the dom field with 30.
)

print(result.unix_cron)
# 0 16 30 10 *
```
