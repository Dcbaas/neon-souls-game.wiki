## Step 1: Initialize the logger
If you want your logs to be stored to a file, then you'll want to do this step
In the main method for your game, add the following lines 

```python
from league import logger_init`
# Call this anywhere at the start of your main method
logger_init()
```