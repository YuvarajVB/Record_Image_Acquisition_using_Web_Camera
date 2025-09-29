# Image Acquisition using Web Camera
# Aim:
 
To write a python program using OpenCV to capture the image from the web camera and do the following image manipulations.  
i) Write the frame as JPG  
ii) Display the video  
iii) Display the video by resizing the window  
iv) Rotate and display the video  

# Software Used
Anaconda - Python 3.7
# Algorithm
## Step 1:
Use cv2.VideoCapture(0) to access web camera.

## Step 2:
Use cv2.imread to read the video or image.

## Step 3:
Use cv2.imwrite to save the image.

## Step 4:
Use cv2.imshow to show the video.

## Step 5:
End the program and close the output video window.

# Program
### Developed By: Gnanendran N  
### Register No: 212223240037

## i) Write the frame as JPG file

```py
import cv2
import matplotlib.pyplot as plt
from IPython.display import clear_output
import time
cap = cv2.VideoCapture(0)
ret, frame = cap.read()
if ret:
    cv2.imwrite("captured_frame.jpg", frame)
cap.release()
captured_image = cv2.imread('captured_frame.jpg')
plt.imshow(captured_image[:,:,::-1])
plt.title('Captured Frame')
plt.axis('off')
plt.show()
```

## ii) Display the video

```py
cap = cv2.VideoCapture(0)
for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    frame_rgb = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)
cap.release()
```


## iii) Display the video by resizing the window
```py
cap = cv2.VideoCapture(0)
for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    resized_frame = cv2.resize(frame, (100, 150))  # Resize to 320x240
    frame_rgb = cv2.cvtColor(resized_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)
cap.release()
```



## iv) Rotate and display the video
```py
cap = cv2.VideoCapture(0)
for i in range(50):
    ret, frame = cap.read()
    if not ret:
        break
    rotated_frame = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    frame_rgb = cv2.cvtColor(rotated_frame, cv2.COLOR_BGR2RGB)
    clear_output(wait=True)
    plt.imshow(frame_rgb)
    plt.axis('off')
    plt.show()
    time.sleep(0.05)
cap.release()
```



## Output

### i) Write the frame as JPG image
<img width="622" height="465" alt="image" src="https://github.com/user-attachments/assets/be261d2a-60e4-402f-9ffd-e0132ffd793b" />


### ii) Display the video
<img width="622" height="465" alt="image" src="https://github.com/user-attachments/assets/9b249611-da1c-4bb9-8c5f-237202857806" />


### iii) Display the video by resizing the window
<img width="315" height="473" alt="image" src="https://github.com/user-attachments/assets/6f781b4d-0731-4793-9917-73a716199828" />


### iv) Rotate and display the video
<img width="354" height="470" alt="image" src="https://github.com/user-attachments/assets/9f23d8b6-eba4-4134-b846-2f5ab061e289" />


## Result:
Thus the image is accessed from webcamera and displayed using openCV.




