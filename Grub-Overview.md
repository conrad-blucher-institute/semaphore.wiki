![grub_logo](https://github.com/user-attachments/assets/90a897da-d685-4b24-a20c-f47cb8710557)

The name _grub_ is a play on word between 'grab' and 'grib' (the NWS data file format).  grub was first created as a set of utility classes to help in dealing with grib2 files in general such as downloading them and extracting data from them.

Grub is a component of the Semaphore platform.  It's purpose is to insulate Semaphore Core from the lack of reliability and the variability of external data sources such as NDFD, Tides & Currents, and Lighthouse among others.

# Grub's Goals and Responsibility

1. Provide a standardized and stable public interface to weather data from various data sources (e.g, return dataframes for all data sources)
2. Obfuscate the tribulations and complexity of getting data from these data sources such as publishing schedule, unavailable lead times, etc. 
3. Simplify using best practices as it regards to using weather data.  For example, always present predictions data for various lead times as a unit identified by reference time.
4. Always provide the latest available prediction data.  Grub is not responsible for keeping historical prediction data although.  Grub should always present the most recent prediction data available. This simplifies both Grub's design and its public interface.
5. (Possibly - future) Support getting predictions for a location regardless of data source (so in this case, Grub would get the most recent predictions for a location across all available data sources).


