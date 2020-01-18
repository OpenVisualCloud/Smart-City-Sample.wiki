The traffic scenario measures vehicle/pedestrian flow for traffic planning purpose.

### Use Case Configuration
Please refer to [`CMake Options`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/cmake.md) for detailed instructions on how to set up traffic scenario.

### Traffic Surveillance
Traffic scenario calculates how many vehicle/pedestrian pass through the camera. 
 
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=1 -DNCAMERAS=5,0,0 -DNANALYTICS=3,0,0 FRAMEWORK=gst ..
```
[[images/traffic/smtc_traffic.png]]

```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=3 -DNCAMERAS=5,0,0 -DNANALYTICS=3,0,0 FRAMEWORK=gst ..
```
[[images/traffic/smtc_traffic2.png]]

