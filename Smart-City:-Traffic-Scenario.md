The traffic scenario measures vehicle/pedestrian flow for traffic planning purpose.

### Use Case Configuration
Please refer to [`CMake Options`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/cmake.md) for detailed instructions on how to set up traffic scenario.

### Traffic Surveillance
Traffic scenario calculates how many vehicle/pedestrian pass through the camera. 
 
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=1 -DNCAMERAS=5 -DNANALYTICS=4 FRAMEWORK=gst ..
```
[[images/traffic/smtc_one_office.png]]

```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=3 -DNCAMERAS=2 -DNANALYTICS=2 FRAMEWORK=gst ..
```
[[images/traffic/smtc_three_offices.png]]

