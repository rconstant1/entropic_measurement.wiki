# Quick Start Guide

Get up and running with entropic_measurement in just a few minutes!

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Install from PyPI

```bash
pip install entropic-measurement
```

### Install from Source

```bash
git clone https://github.com/rconstant1/entropic_measurement.git
cd entropic_measurement
pip install -e .
```

## Basic Usage

### Simple Example

```python
import entropic_measurement as em

# Create a measurement instance
measurement = em.Measurement()

# Add some data points
data = [1.2, 2.3, 1.8, 2.1, 1.9]
measurement.add_data(data)

# Calculate entropy
entropy = measurement.calculate_entropy()
print(f"Entropy: {entropy}")
```

### Advanced Example

```python
import entropic_measurement as em
import numpy as np

# Generate sample data
data = np.random.normal(0, 1, 1000)

# Create measurement with custom parameters
measurement = em.Measurement(
    bins=50,
    method='histogram'
)

# Process the data
measurement.add_data(data)
results = measurement.analyze()

print(f"Entropy: {results.entropy}")
print(f"Information: {results.information}")
print(f"Complexity: {results.complexity}")
```

## Key Features

- **Easy Installation**: Install via pip or from source
- **Simple API**: Intuitive methods for entropy calculation
- **Multiple Methods**: Support for various entropy estimation techniques
- **Flexible Input**: Works with lists, numpy arrays, and pandas Series
- **Comprehensive Analysis**: Beyond basic entropy calculation

## Next Steps

- Check out the [API Documentation](API-Documentation) for detailed method references
- See [Examples](Examples) for more use cases
- Read about [Theory and Background](Theory) to understand the algorithms
- Visit [Troubleshooting](Troubleshooting) if you encounter issues

## Need Help?

- [Open an issue](https://github.com/rconstant1/entropic_measurement/issues) for bugs or feature requests
- Check existing [discussions](https://github.com/rconstant1/entropic_measurement/discussions) for community support
- Review the [FAQ](FAQ) for common questions