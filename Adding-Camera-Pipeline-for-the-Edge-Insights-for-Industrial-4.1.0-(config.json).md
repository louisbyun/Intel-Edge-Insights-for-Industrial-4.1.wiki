Path 1: {MYPATH}/Edge_Insights_for_Industrial_4.1.0/IEdgeInsights/EdgeVideoAnalyticsMicroservice/eii/config.json
Path 2: {MYPATH}/Edge_Insights_for_Industrial_4.1.0/IEdgeInsights/build/eii/eii_config.json

Type: USB (V4l2) Camera
Note: HD Pro Webcam C920 (USB3.0 slot)

/Edge_Insights_for_Industrial_4.1.0/IEdgeInsights/build/multi_instance/EdgeVideoAnalyticsMicroservice1

```
<code>
    "pipeline": "v4l2src device=/dev/video0 name=source ! video/x-raw,format=YUY2 ! videoconvert ! video/x-raw,format=BGR ! appsink name=destination",
    "publish_frame": true,
    "encoding": {
        "level": 95,
        "type": "jpeg"
    },  
</code>
```
![Screenshot from 2023-10-11 15-32-20](https://github.com/louisbyun/Intel-Edge-Insights-for-Industrial-4.1/assets/55345082/4a59a59b-4395-4407-a5ee-82873e480bf8)


