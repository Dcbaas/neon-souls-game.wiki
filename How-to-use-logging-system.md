## Initialize the logger
If you want your logs to be stored to a file, then you'll want to do this step
In the main method for your game, add the following lines 

```python
from league import logger_init`

# Call this anywhere at the start of your main method
logger_init()
```
This will do all the logger setup for you

## Using the logger
Logging is a built in feature of python. To log anything add this import statement and follow the examples below

```python
import logging

logger = logging.getLogger('NAME OF CLASS HERE') # Make sure to change 'NAME OF CLASS HERE' to something meaningful.

# Now that you have the logging package you can do various levels of logging
logger.debug('This is a debug statement')
logger.info('This is an info statement')
logger.warning('This is a warning statement')
logger.error('This is an error statement')
logger.fatal('This is a fatal statement')
```