# Datasets

Used:

* [Alcala](#ALCALA)
* [Argoverse](#Argoverse)
* [KITTI](#KITT)

Not Used:

* [KAIST](#Kaist)
* [NuScenes](#NuScenes) (\* with reserve. lot of type6 in Boston)
* [Apolloscape](#APOLLOSCAPE)
* [Robotcar](#Robotcar)
* [Lyft5](#Lyft5)
* [Pandaset](#Pandaset)
* [Carla](#Carla)

check this out https://scale.com/open-datasets

# Carla

After a short investigation, we won't use this method yet

---

# KITTI  

ICRA 2020

KITTI-2011
```
├── 2011_09_30_drive_0018_sync
├── 2011_09_30_drive_0020_sync
├── 2011_09_30_drive_0027_sync
├── 2011_09_30_drive_0028_sync
├── 2011_09_30_drive_0033_sync
├── 2011_09_30_drive_0034_sync
├── 2011_10_03_drive_0027_sync
└── 2011_10_03_drive_0034_sync
```

search for other seq? redo the labelling?

KITTI-360
```
├── 2013_05_28_drive_0000_sync
├── 2013_05_28_drive_0002_sync
├── 2013_05_28_drive_0003_sync
├── 2013_05_28_drive_0004_sync
├── 2013_05_28_drive_0005_sync
├── 2013_05_28_drive_0006_sync
├── 2013_05_28_drive_0007_sync
├── 2013_05_28_drive_0009_sync
└── 2013_05_28_drive_0010_sync
```

---

# APOLLOSCAPE
FROM i7g4 ``/media/RAIDONE/DATASETS/Apolloscapes/Road11/image/GZ20180310B``

[Documentation](http://apolloscape.auto/) Beijing, China

Sequences have huge roads with avenues, too big

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101793289-e9e66d80-3b05-11eb-8cf9-2c01a2472e41.png" height="200">
</p>


---

# Argoverse

[STEREO + LIDAR]

65 sequences in the training for [3d tracking task](https://www.argoverse.org/tasks.html) , divided in 4 compressed parts

FROM i7g4 
```
/media/RAIDONE/DATASETS/ARGO/only_center_camera/train1
/media/RAIDONE/DATASETS/ARGO/only_center_camera/train2
/media/RAIDONE/DATASETS/ARGO/only_center_camera/train3
/media/RAIDONE/DATASETS/ARGO/only_center_camera/train4
```

Images are from Miami and Pittsburgh. Some intersections are huge but someones in Miami seem ok.

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101794531-41d1a400-3b07-11eb-8ac7-187c91393edd.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101794847-9543f200-3b07-11eb-89c0-dd0af8c51bdf.png" height="200">
</p>


---

# Robotcar (oxford) 

from i7g4 ``/media/RAIDONE/DATASETS/oxford_img_bb``

"all-year" long dataset, but the number of intersections is reduced

[Oxford documentation](https://robotcar-dataset.robots.ox.ac.uk/documentation/)

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101792951-94aa5c00-3b05-11eb-807d-58af3fa643f9.png" height="200">
</p>


---

# Lyft5

Downloaded file is ``train.tar`` from ``perception dataset``

[lyft](https://self-driving.lyft.com/level5/data/)

/media/ballardini/7D3AD71E1EACC626/DATASET/JournalVersion/LYFT/

** PNG to MP4

Use ``generate.videos.bash``

Even though some intersections are present, most of the sequences are in big avenues; not worth it

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101796903-b9083780-3b09-11eb-893a-93ae4ab40db5.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101797828-bd812000-3b0a-11eb-8730-de6198c2430e.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101797935-d5f13a80-3b0a-11eb-8ee1-94249d2d7afc.png" height="200">
</p>

---

# Pandaset 					3 zips in download

San Francisco; 158 short sequences, 4 seconds each

Downloaded 
``pandaset_pandaset_0.zip``
``pandaset_pandaset_1.zip``
``pandaset_pandaset_2.zip``

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101798733-bc042780-3b0b-11eb-9d83-e5520503551f.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101799091-05547700-3b0c-11eb-84bd-d0ec9c28d680.png" height="200">
<img src="https://user-images.githubusercontent.com/3965650/101799156-1c936480-3b0c-11eb-8044-8a590efd5b30.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101799283-464c8b80-3b0c-11eb-8a83-4d49d462b946.png" height="200">
</p>

---

# NuScenes 				
from Boston and Singapore - [nuscenes](https://www.nuscenes.org/download) 10 parts, US or ASIA should be just mirrors, even thought some compressed folders have different names.

v1.0-trainval01_blobs_camera.tgz
/media/ballardini/7D3AD71E1EACC626/DATASET/JournalVersion/NUSCENES/

Might be interesting for the TYPE-6 , 4-way, crossings. Long sequences + Boston seems good.

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101800670-cd4e3380-3b0d-11eb-8930-ba4b9328caae.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101800730-e22ac700-3b0d-11eb-80d4-11aaa953aa97.png" height="200">
<img src="https://user-images.githubusercontent.com/3965650/101800970-2b7b1680-3b0e-11eb-87d3-1f458fee4b65.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101801415-975d7f00-3b0e-11eb-8784-c8788e0957d5.png" height="200">
</p>

---

# Waymo 

---

# Kaist

(website)[https://irap.kaist.ac.kr/dataset/]

not too many small/acceptable intersections, (see maps here)[https://irap.kaist.ac.kr/dataset/download_2.html]

<p align="center">
<img src="https://user-images.githubusercontent.com/3965650/101802161-6b8ec900-3b0f-11eb-8790-6ea11e1d994d.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101802199-734e6d80-3b0f-11eb-8be5-e0bc56930f3f.png" height="200">
<img src="https://user-images.githubusercontent.com/3965650/101802220-79dce500-3b0f-11eb-8fa1-d1bbb6142895.png" height="200"> <img src="https://user-images.githubusercontent.com/3965650/101802251-7fd2c600-3b0f-11eb-8af6-e5f11f3c2013.png" height="200">
</p>

---


# ALCALA

Images from raw files are 1920x1200 - resize as needed.

** RAW to MP4
```
ffmpeg -f rawvideo -pixel_format bayer_rggb8 -video_size 1920x1200 -framerate 10 -i filename.raw -vf scale=640:-1 -c:v libx264 filename.mp4
```

** Extract PNG from RAW
```
ffmpeg -f rawvideo -pixel_format bayer_rggb8 -video_size 1920x1200 -framerate 10 -i filename.raw -vf scale=640:-1 folder/%010d.png
```

