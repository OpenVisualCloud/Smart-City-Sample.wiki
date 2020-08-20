### General Design

The sample can scale to multiple regional offices in a distributed design. Each regional office manages an array of sensors. The sensor information is processed locally for low-latency responses, and then aggregated to the cloud central office for summary and presentation. Each office has local storage for recording sensor data, and also uploads a subset of the recordings to the central office for permanent archival or post-processing.  

<IMG src="images/distributed-design.png" height="450px">

### Office Design

Within each regional office, multiple services are designed around the database operations, each retrieves the work order by querying the database and submits the processing results back into the database.

<IMG src="images/data-centric-design.png" height="450px">

For example, the camera discovery service starts by registering itself to the database, and then scan the network for available cameras. For any available cameras, the camera discovery service pairs them with the provisioning parameters (stored in the database) and then registers the cameras into the database. At the same time, the analytics instances search for available idle cameras and attach to them to start streaming, recording and analytics. The processed results are sent back to the database for post-processing (such as creating alerts or performing smart-upload.)   

### See Also

- [Database Search Language](https://github.com/OpenVisualCloud/Smart-City-Sample/blob/master/doc/search.md)  

