### Problem Statement

The smart stadium scenario focuses on different counting techniques, including entrance people counting, service-point queue counting, and stadium seating zone crowd counting. Each use case implemented different gva plugin, IR models and custom transform to suit for different counting requirement. We will compare them below. 

### Use Case Configuration
Please refer to [`CMake Options`](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/cmake.md) for detailed instructions on how to set up each use case.

### People Counting
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=stadium -DNOFFICES=1 -DNCAMERAS=8,0,0 -DNANALYTICS=8,0,0 FRAMEWORK=gst ..
```
[[images/smtc_people_counting.png]]

### Crowd Counting
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=stadium -DNOFFICES=1 -DNCAMERAS=0,8,0 -DNANALYTICS=0,8,0 FRAMEWORK=gst ..
```
[[images/smtc_crowd_counting.png]] 

### Queue Counting
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=stadium -DNOFFICES=1 -DNCAMERAS=0,0,8 -DNANALYTICS=0,0,8 FRAMEWORK=gst ..
```
[[images/smtc_queue_counting.png]]

### Combined Use Cases
```
cd build
cmake -DPLATFORM=Xeon -DSCENARIO=stadium -DNOFFICES=1 -DNCAMERAS=2,2,2 -DNANALYTICS=2,2,2 FRAMEWORK=gst ..
```
[[images/smart_stadium1.png]]
[[images/smart_stadium2.png]]
[[images/smart_stadium3.png]]