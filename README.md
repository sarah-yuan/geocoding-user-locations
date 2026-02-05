# Geocoding User-Reported Locations

This repository contains a Jupyter notebook that completes the following tasks:

- Extracts user-level and experience-level locations from JSON data
- Canonicalizes and geocodes all reported locations
- Adds latitude and longitude to each location
- Writes an augmented geocoded JSON file
- Constructs an MSA × Year panel using U.S. Census CBSA boundaries
- Counts unique individuals per MSA-year

## Files
- `URAP.ipynb`: Main analysis notebook
- `sample_1000_20240401.json`: Original input data
- `sample_1000_20240401_geocoded.json`: Augmented output with coordinates
- `geocode_cache.pkl`: Cached geocoding results for performance

## Notes
- Geocoding is cached to scale with large datasets
- MSA assignment is done via spatial point-in-polygon joins
- Panel counts unique people to avoid double-counting
