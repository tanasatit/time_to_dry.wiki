## 🌦 **Data Sources**

The system collects data from two primary sources:

1. **KidBright Microcontroller (TimeToDry Table)**  
   - Collected every few minutes during active drying tests  
   - **Attributes include**:
     - `temp_in`: Temperature inside the clothes
     - `temp_out`: Ambient temperature near the clothes
     - `hum_in`: Humidity inside the clothes
     - `hum_out`: Ambient humidity
     - `light`: Light intensity (used to estimate sunlight)
     - `test_id`: Test identifier for experiment grouping  
   - Purpose: Monitor real-world drying conditions

2. **TMD API via Node-RED (TMD Table)**  
   - Collected every 3 hours from an external weather service  
   - **Attributes include**:
     - `timestamp`: Time of data retrieval
     - `temperature`, `humidity`, `rainfall`: Weather information  
   - Purpose: Augment sensor readings with broader atmospheric context

An additional table, **`combined_data`**, merges the above two data sources to create a complete dataset for accurate drying time estimation and predictive analytics.