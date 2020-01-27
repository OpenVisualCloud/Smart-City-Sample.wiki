The traffic scenario measures vehicle/pedestrian flow for traffic planning purpose.  

### Configuration

Follow the [Build Options](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/cmake.md) to set up the traffic scenario. 

```bash
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=1 -DNCAMERAS=5 -DNANALYTICS=4 ..
make
```

[[images/traffic/smtc_one_office.png]]

To setup multiple offices (<=3), specify the `NOFFICES` value during `cmake', as follows:   

```bash
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=traffic -DNOFFICES=3 -DNCAMERAS=2 -DNANALYTICS=2 ..
make
```

[[images/traffic/smtc_three_offices.png]]

### Map UI

The sample shows a map centered around the office location(s) and the sensors. You can move around the map to zoom in to specific sensor location. The line between a sensor and the office shows the data rate and the connection status: a **black** line means the sensor is not connected, <font color="green">**green**</font> connected, and <font color="red">**red**</font> disconnected. 

Hover the the sensor icon to show the sensor information, and click on it to show the sensor recordings (the most recent few seconds.) You can click on the video to review the detailed sensor recordings. Above the sensor there is the statistics icon, where you can click to reveal the traffic statistics chart. 

Click the [[images/layout.png]] icon  to configure the sample layout, and the [[images/setting.png]] icon to configure the sample setting:  

| Layout | Setting |
|:-------:|:-------:|
|<IMG src="images/traffic/layout.png" width="100%"></IMG>|<IMG src="images/traffic/settings.png" width="100%"></IMG>|

### Recording UI

Double click any of the sensors to go to the recording page to review the sensor recordings. At the search box, type in the sensor id or simply `sensor=*` to show all sensor recordings. The list of available recordings is shown at the right. Drag any recording onto the video panel to playback the recording.   

[[images/traffic/smart_traffic2.png]]

Click the [[images/zoom-in.png]] icon and drag a recording to the video panel to show the recordings with detailed analytics annotations. Click the [[images/zoom-out.png]] icon to go back to the recording page.  

[[images/traffic/smart_traffic3.png]]

### See Also:

- [Customize Sensors](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/sensor/README.md)    
- [Customize Map](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/extend.md)   
- [GStreamer Video Analytics Plugins](https://github.com/opencv/gst-video-analytics/wiki/Getting-Started-Guide-%5BR3.1%202019%5D)     
- [Object Detection Model](https://docs.openvinotoolkit.org/2019_R1/_person_vehicle_bike_detection_crossroad_0078_description_person_vehicle_bike_detection_crossroad_0078.html)    
- [Intel OpenVINO Pre-trained Models](https://docs.openvinotoolkit.org/2019_R1/_docs_Pre_Trained_Models.html)  
