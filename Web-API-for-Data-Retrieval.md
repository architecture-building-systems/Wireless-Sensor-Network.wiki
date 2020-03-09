The measurement data can be access through a web-interface:

http://<span></span>www.[YOUR URL.COM]/export.export.php?node_id=[YOUR NODE ID]&token=[YOUR TOKEN]&campaign_name=[YOUR CAMPAIGN NAME]&campaign_description=[YOUR CAMPAIGN DESCRIPTION]&date_start=[YOUR START DATE]&date_end=[YOUR END DATE]

[YOUR NODE ID] is a single node ID (e.g. '801') or a comma-separated list of node IDs (e.g. '801,802,805'). If a campaign name ([YOUR CAMPAIGN NAME]) is provided, [YOUR NODE ID] can be set to 'all'. In that case, all node IDs registered to a campaign name will be retrieved. The output data is json-formatted.

### Example: 
**Node ID:** 801 <br/>
**Sensor Description:** SHT31 <br/>
**Measured Entities:** Air Temperature (indoor), Relative Humidity (indoor) <br/>
**Measurement Units:** °C, % <br/>
**Sensor Module Type:** 2 <br/>
**Number of Values:** 2 <br/>
**Campaign Name:** "Measurement Campaign Winter 18/19" <br/>
**Campaign Description:** "Building 3" <br/>
**Measurement Timestamps:** 1583780593, 1583780294, 1583779393 (UNIX Timestamps)<br/>
**Measured Temperatures:** 21.7609, 21.8757, :21.7742 <br/>
**Measured Humidities:** 51.0765, 50.7057, 48.9708 <br/>

**Node ID:** 805 <br/>
**Sensor Description:** Heat flux <br/>
**Measured Entities:** Heat Flux <br/>
**Measurement Units:** W/m2 <br/>
**Sensor Module Type:** 7 <br/>
**Number of Values:** 1 <br/>
**Campaign Name:** "Measurement Campaign Winter 18/19" <br/>
**Campaign Description:** "Building 3" <br/>
**Measurement Timestamps:** 1583780845, 1583780545, 1583780245 (UNIX Timestamps)<br/>
**Measured Heat Flux:** 23.8, 27.5, 28.9 <br/>

**JSON Formated Data:**
```json
[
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
            "number_of_values":2,
            "campaign_name":"Measurement Campaign Winter 18/19",
            "campaign_description":"Building 3"
         }
      ],
      [
         {
            "date":1583780593,
            "value":21.7609
         },
         {
            "date":1583780294,
            "value":21.8757
         },
         {
            "date":1583779393,
            "value":21.7742
         }
      ],
      [
         {
            "date":1583780593,
            "value":51.0765
         },
         {
            "date":1583780294,
            "value":50.7057
         },
         {
            "date":1583779393,
            "value":48.9708
         }
      ]
   ],
   [
      [
         {
            "node_id":805,
            "units":[
               "W\/m2"
            ],
            "description":[
               "Heat flux"
            ],
            "entities":[
               "heat flux"
            ],
            "sensorModuleType":7,
            "number_of_values":1,
            "campaign_name":"Measurement Campaign Winter 18/19",
            "campaign_description":"Building 3"
         }
      ],
      [
         {
            "date":1583780845,
            "value":23.8
         },
         {
            "date":1583780545,
            "value":27.5
         },
         {
            "date":1583780245,
            "value":28.9
         }
      ]
   ]
]
```