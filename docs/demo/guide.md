# Trail guide

A short walk for a **clear morning**. Bring water, a map and someone who likes birds.

## Before you go

- [x] Check the weather
- [x] Charge your phone
- [ ] Pack the good sandwiches

| Stop | Distance | Look for |
|---|---|---|
| Old bridge | 1.2 km | Kingfishers |
| Pine ridge | 3.5 km | The long view |
| Lake shore | 5.0 km | Flat stones |

> Go slowly. The ridge is better than the summit.

## Plan your pace

```python
def hours(km, climb_m):
    """One hour per 5 km, plus one per 600 m of climb."""
    return km / 5 + climb_m / 600

print(round(hours(5.0, 240), 1))
```

Back at the car by lunch. See the [bird list](birds.md) for what we saw last time.
