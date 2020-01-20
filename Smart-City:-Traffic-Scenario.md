The traffic scenario measures vehicle/pedestrian flow for traffic planning purpose.  

### Use Case Configuration
Please refer to [`CMake Options`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/cmake.md) for detailed instructions on how to set up traffic scenario. Please refer to [`Customize Sensors`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/sensor/README.md) and [`Customize Map`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/extend.md) on how to customize map, camera, office configuration.

### Traffic Surveillance
Traffic scenario calculates how many vehicle/pedestrian pass through the camera. [`gvadetect`](https://github.com/opencv/gst-video-analytics/wiki/gvadetect) plus [`person-vehicle-bike-detection-crossroad-0078`](https://docs.openvinotoolkit.org/2019_R1/_person_vehicle_bike_detection_crossroad_0078_description_person_vehicle_bike_detection_crossroad_0078.html) are used to detect vehicle/bike/person in the frame as bounding box. Please refer to [`GVA plugin`](https://github.com/opencv/gst-video-analytics/wiki/Getting-Started-Guide-%5BR3.1%202019%5D) (Gstreamer Video Analytics plugin) and [`OpenVino Pre-Trained Models`](https://docs.openvinotoolkit.org/2019_R1/_docs_Pre_Trained_Models.html) to know more details about VA pipeline selection.
 
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=1 -DNCAMERAS=5 -DNANALYTICS=4 FRAMEWORK=gst ..
```
[[images/traffic/smtc_one_office.png]]

Different from stadium scenario, traffic scenario can deploy multiple offices. Below is an example of deploying three offices with two cameras on each office. 

```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=3 -DNCAMERAS=2 -DNANALYTICS=2 FRAMEWORK=gst ..
```
[[images/traffic/smtc_three_offices.png]]

### UI configuration
You can move around real-time camera display screen, track the statistic window and look into each analytics result. Besides, we provide layout configuration and settings configuration to suit for different video analytics and display requirement. 

- Smart Traffic main UI page (click the layout icon [[images/layout.png]] to configure your preferred layout, click the settings icon [[images/setting.png]] to configure VA configuration)

| Layout Configuration| Settings Configuration|
|:-------:|:-------:|
|<IMG src="images/traffic/layout.png" width="100%"></IMG>|<IMG src="images/traffic/settings.png" width="100%"></IMG>|

- Smart Traffic Camera Surveillance page (double click any of the cameras to switch to camera surveillance page, input the sensor id or set sensor=* for all, drag video into the main window)

[[images/traffic/smart_traffic2.png]]

- Smart Traffic VA analysis page (click the zoom-in icon [[images/zoom-in.png]] and drag video into the main window to enter the VA analysis page, click the zoom-out icon [[images/zoom-out.png]] to get back to camera surveillance page)

[[images/traffic/smart_traffic3.png]]