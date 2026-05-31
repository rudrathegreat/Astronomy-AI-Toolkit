# Example: PTA Noise Modelling
Building a Gaussian Process noise model using `enterprise`.

```python
from enterprise.pulsar import Pulsar
import enterprise.signals.parameter as parameter
import enterprise.signals.white_signals as white_signals
import enterprise.signals.gp_signals as gp_signals
import enterprise.signals.utils as utils
from enterprise.signals import signal_base

# Load pulsar data
psr = Pulsar("models/J1909-3744.par", "data/J1909-3744.tim")

# Setup White Noise (EFAC)
efac = parameter.Constant(1.01)
ef = white_signals.MeasurementNoise(efac=efac)

# Setup Red Noise (Power-law GP)
log10_A = parameter.Uniform(-18, -11)('red_noise_log10_A')
gamma = parameter.Uniform(0, 7)('red_noise_gamma')
powerlaw = utils.powerlaw(log10_A=log10_A, gamma=gamma)
red = gp_signals.FourierBasisGP(powerlaw, components=30)

# Combine signals
model = ef + red
pta = signal_base.PTA([model(psr)])

# Run MCMC sampler
# ...
```
