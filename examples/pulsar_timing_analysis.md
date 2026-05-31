# Example: Pulsar Timing Analysis
This example demonstrates a PINT-based timing model fit for PSR J1909-3744.

```python
import pint.models as models
import pint.toa as toa
import pint.fitter as fitter
import matplotlib.pyplot as plt

# Load timing model and arrival times
model = models.get_model("models/PSR_J1909-3744.par")
toas = toa.get_TOAs("data/PSR_J1909-3744.tim")

# Print pre-fit summary
print(f"Pre-fit residual RMS: {toas.get_mjds().size} TOAs")

# Perform weighted least-squares fit
wls = fitter.WLSFitter(toas, model)
wls.fit_toas()

# Print post-fit results
print("Best fit parameters:")
print(f"F0: {wls.model.F0.value} +/- {wls.model.F0.uncertainty}")
print(f"F1: {wls.model.F1.value} +/- {wls.model.F1.uncertainty}")

# Plot residuals
plt.errorbar(toas.get_mjds().value, wls.resids.time_resids.to('us').value,
             yerr=toas.get_errors().to('us').value, fmt='o', color='navy')
plt.xlabel("MJD")
plt.ylabel("Residuals (us)")
plt.title("PSR J1909-3744 Post-Fit Residuals")
plt.savefig("results/residuals.pdf", bbox_inches='tight')
```
