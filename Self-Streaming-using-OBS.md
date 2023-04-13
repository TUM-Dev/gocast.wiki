If your course takes place in a lecture hall that is not equipped with automatic live-streaming hardware, but you still want to stream and record it, you can use our selfstreaming feature using OBS:

## Install OBS

Download and install OBS from here: https://obsproject.com/
Upon the first start You'll get asked to set a few default values. This can be canceled.

![image](https://user-images.githubusercontent.com/44805696/231695161-6525ef6a-118f-44a8-a8e0-f67eb930d0b4.png)

Under Settings -> Video, set some sensible values. We recommend a resolution of 1920x1080 and 30 FPS. A good video bitrate under Settings -> Output would be around 2500 Kbps.

. | .
--- | ---
![image](https://user-images.githubusercontent.com/44805696/231698135-e61a0494-7eb3-4fed-8626-2d50d20e5f86.png) | ![image](https://user-images.githubusercontent.com/44805696/231698295-41b0d9ca-f4cd-4c40-b1b6-2df8050720d5.png)



Next add a new source according to this guide: https://obsproject.com/wiki/Sources-Guide. For starters, a screen capture and mic should be sufficient.

## Create a lecture

In the admin panel of your course, create a lecture. Make sure that the scheduled time is when you want to stream your lecture and the lecture hall is set to 'Self streaming': 

![image](https://user-images.githubusercontent.com/44805696/231695838-592ed399-fb53-4e46-ab9d-235b7ead6f97.png)

In your stream list, you can now reveal the secrets needed to start the stream: 

![image](https://user-images.githubusercontent.com/44805696/231696390-96c16d91-7c92-4c36-b5fc-979db976570c.png)

Head back to OBS and enter these secrets under Settings -> Stream:

![image](https://user-images.githubusercontent.com/44805696/231696903-22fedbb3-24c7-4839-b249-22f8746b08bd.png)

You can now start your stream. To be on the save side, we also recommend recording the lecture locally: 

![image](https://user-images.githubusercontent.com/44805696/231697706-f4099350-bb4a-43bf-9dd2-12c605268bf5.png)
