The measurement data can be access through a web-interface:
http://<span></span>www.[YOUR URL.COM]/export.export.php?node_id=[YOUR NODE ID]&token=[YOUR TOKEN]&campaign_name=[YOUR CAMPAIGN NAME]&campaign_description=[YOUR CAMPAIGN DESCRIPTION]&date_start=[YOUR START DATE]&date_end=[YOUR END DATE]

The output data is json-formatted.

### Example: 
**Node ID:** 801 <br/>
**Sensor Description:** SHT31 <br/>
**Measured Entities:** Air Temperature (indoor), Relative Humidity (indoor) <br/>
**Measurement Units:** °C, % <br/>
**Sensor Module Type:** 2 <br/>
**Number of Values:** 2 <br/>
**Measurement Timestamps:** 1583770093, 1583769793, 1583769493 (UNIX Timestamps)<br/>
**Measured Temperatures:** 22.0306, 22.0439, 22.0306 <br/>
**Measured Humidities:** 55.7504, 55.7504, 55.9426 <br/>
**JSON Formated Data:**
```json
[
   [
      {
         "node_id":801,
         "units":[
            "\u00b0C",
            "%"
         ],
         "description":[
            "SHT31"
         ],
         "entities":[
            "air temperature (indoor)",
            "relative humidity (indoor)"
         ],
         "sensorModuleType":2,
         "number_of_values":2
      }
   ],
   [
      {
         "date":1583770093,
         "value":22.0306
      },
      {
         "date":1583769793,
         "value":22.0439
      },
      {
         "date":1583769493,
         "value":22.0306
      }
   ],
   [
      {
         "date":1583770093,
         "value":55.6527
      },
      {
         "date":1583769793,
         "value":55.7504
      },
      {
         "date":1583769493,
         "value":55.9426
      }
   ]
]
```