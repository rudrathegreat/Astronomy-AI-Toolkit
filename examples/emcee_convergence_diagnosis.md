# Example: emcee Convergence Diagnosis
Calculating autocorrelation time and thinned posterior samples.

```python
import emcee
import numpy as np

# Load backend chain database
reader = emcee.backends.HDF5Backend("chains/sampler.h5", read_only=True)
tau = reader.get_autocorr_time()
print(f"Autocorrelation time: {tau} steps")

# Thin samples and discard burn-in
burn_in = int(2.5 * np.max(tau))
thin = int(0.5 * np.min(tau))
flat_samples = reader.get_chain(discard=burn_in, thin=thin, flat=True)
print(f"Flat samples shape: {flat_samples.shape}")
```
