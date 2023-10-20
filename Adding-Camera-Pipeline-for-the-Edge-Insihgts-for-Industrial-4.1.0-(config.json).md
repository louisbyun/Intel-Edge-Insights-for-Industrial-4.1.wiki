Path: {MYPATH}/Edge_Insights_for_Industrial_4.1.0/IEdgeInsights/EdgeVideoAnalyticsMicroservice/eii/config.json
Type: USB (V4l2) Camera
Note: HD Pro Webcam C920 (USB3.0 slot)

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
