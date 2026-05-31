# Example: Bilby Parameter Estimation
Fitting a sine-wave model representing orbital modulation to radial velocity data.

```python
import bilby
import numpy as np

# Define likelihood function
class SineLikelihood(bilby.Likelihood):
    def __init__(self, x, y, yerr):
        super().__init__(parameters={'amp': None, 'freq': None, 'phase': None})
        self.x = x
        self.y = y
        self.yerr = yerr
        
    def log_likelihood(self):
        model = self.parameters['amp'] * np.sin(2 * np.pi * self.parameters['freq'] * self.x + self.parameters['phase'])
        return -0.5 * np.sum(((self.y - model) / self.yerr) ** 2)
```
