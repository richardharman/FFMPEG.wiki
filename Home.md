This was inserted into python it exported 1 frame per footage, resizing it 480x270. 

os.system('ffmpeg -i ' + filename + ' -vframes 1 -s 480x270 ' + filename.split('.')[0] + '.png')


//This is the Python Script:
import os
import subprocess

path = "/Volumes/GTECH_4TB/2018/Progammatic Edit/Home Care Ecomm MP4/Day_01"
os.chdir(path)

for (dirpath, dirnames, filenames) in os.walk(path):
    for filename in filenames:
        if filename.endswith('.mp4'):
            os.system('ffmpeg -i ' + filename + ' -vframes 1 -s 480x270 ' + filename.split('.')[0] + '.jpeg')