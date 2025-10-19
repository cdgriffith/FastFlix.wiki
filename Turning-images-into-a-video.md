In FastFlix it is possible to use encoders that are in `ffmpeg` like `libx264` and `libx265` to turn a directory full of image into a video. 

# Concatenation Builder

Instead of loading through the normal source button, you will need to go to `tools` > `Concatenation Builder`

<img alt="Concatenation Builder" src="https://github.com/user-attachments/assets/bf84b4d9-8c8d-49e3-8567-b293b435ef59" />

# Load Directory

<img alt="Load Directory" src="https://github.com/user-attachments/assets/e3cc8a54-2c74-4095-9fc7-0e21c209dda2" />

The directory with your images may appear empty, but that is just a quirk of the underlying libraries of this software. 

<img alt="Empty Directory Has Stuff" src="https://github.com/user-attachments/assets/dc6d12d6-a3a4-4ff0-9e33-286a03716ec3" />

# Re-order and Remove extra files
 
Make sure all the image files are the same dimension, and that there are not extra files loaded in from that directory. 

Keep in mind if you have over 100 files, it will skip this step and order by file name. So make sure numbering is padded, like `image_00001.jpg`, `image_00010.jpg` not `image_1.jpg`, `image_10.jpg` 

<img alt="Sort" src="https://github.com/user-attachments/assets/c302cee6-85b9-4f6c-91dd-7c67fe7f427d" />

# Set Frame Rate

Make sure to manually specify a frame rate you want for the video in the `Advanced` tab (I set input and output to the same), and change vsync to constant frame rate `cfr`. 

<img alt="Frame Rate" src="https://github.com/user-attachments/assets/e14c0847-b66b-4d9f-acd6-a153876c19b3" />

