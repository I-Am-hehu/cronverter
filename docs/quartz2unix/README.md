# quartz2unix

Converts a quartz cron expression to a unix cron expression.

```python
from cronverter import quartz2unix

result = quartz2unix.convert("42 0 16 19W 10 ? 2025")

print(result.quartz_cron)
# 42 0 16 19W 10 ? 2025

print(result.unix_cron)
# 0 16 19 10 *

print(result.data_loss)
# [<DataLossCause.SECOND_WAS_NOT_ZERO: 'second field was not 0'>, <DataLossCause.DOM_CONTAINED_W: 'dom field contained the special character W'>, <DataLossCause.DOW_WAS_QUESTIONMARK: 'dow field was the special character ?'>, <DataLossCause.YEAR_WAS_DEFINED: 'optional year field was defined'>]
```

Use the following commands for further explanation:

```python
from cronverter import quartz2unix

help(quartz2unix.convert)
help(quartz2unix.Quartz2UnixResult)
help(quartz2unix.DataLossCause)
```
