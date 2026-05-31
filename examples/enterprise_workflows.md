# Example: Enterprise Workflows
This walkthrough details executing a multi-pulsar Hellings-Downs correlation GWB search.

1. Load all timing data:
```python
pulsars = []
for name in ['J1909-3744', 'J0437-4715', 'J1713+0747']:
    pulsars.append(Pulsar(f"models/{name}.par", f"data/{name}.tim"))
```

2. Configure spatial correlations:
```python
import enterprise.signals.coupling as coupling
spatial_corr = coupling.hellings_downs()
```

3. Setup GWB common signal and compile PTA likelihood.
