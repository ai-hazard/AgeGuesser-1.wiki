Ageguesser backend is built using FastAPI and served using gunicorn, a WSGI HTTP server.

# Endpoints
## [GET] /models.{type}.list
List all the available models.<br/>
### Path Parameters
* type
  * age
  * face
  * all

### Response (example)
```
{
  "message": "OK",
  "method": "GET",
  "status-code": 200,
  "timestamp": "2021-12-27T21:51:43.640143",
  "url": "http://backend.ageguesser.com/models.all.list",
  "data": {
    "effnetv1_b0": {
      "name": "Age Estimation v1",
      "backbone": "EfficientNet-B0",
      "info": "MAE: 3 - STD: 2"
    },
    "effnetv2_b0_torch": {
      "name": "Age Estimation v2",
      "backbone": "EfficientNetV2-B0",
      "info": "MAE: 3 - STD 1.3"
    },
    "yolov5s": {
      "name": "Face Detection v1",
      "backbone": "YoloV5s",
      "info": "mAP: 0.9"
    }
  }
}
```

## [POST] /models.age.predict

Content-Type: multipart/form-data

### Parameters
* file
  * image file to be analysed
* model (str)
  * model id of choice 
* img_base64 (str, optional)
* orientation (int, optional)
  * 0 (0°) 
  * 3 (180°)
  * 6 (270°)
  * 8 (90°)
* extract_faces (bool)
  * true/false

### Response (example)
```
{
  "faces": [
    {
      "x": 20,
      "y": 35,
      "w": 100,
      "h": 150,
      "face_probability": 0.9,
      "age": 23
    }
  ],
  "message": "OK",
  "status": 200
}
```
## [POST] /models.face.predict
Content-Type: multipart/form-data

### Response (example)
```
{
  "faces": [
    {
      "x": 20,
      "y": 35,
      "w": 100,
      "h": 150,
      "face_probability": 0.9
    }
  ],
  "message": "OK",
  "status": 200
}
```