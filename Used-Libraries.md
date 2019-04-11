### Adafruit_LSM303
This library is implemented to get readings from the Accelerometer. read() function gives back two tuples each made of three elements. The first tuple is the most important because it provides orientation data, the useful information for the project. 
```python
import Adafruit_LSM303
mylsm = Adafruit_LSM303.LSM303()
mylsm.read
```