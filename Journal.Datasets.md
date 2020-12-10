# Datasets

 check this out https://scale.com/open-datasets

* Carla

After a short investigation, we won't use this method yet

---

* KITTI (otras secuencias) 

---

* APOLLOSCAPE
FROM i7g4 ``/media/RAIDONE/DATASETS/Apolloscapes/Road11/image/GZ20180310B``

---

* Argoverse
FROM i7g4 
``/media/RAIDONE/DATASETS/ARGO/only_center_camera/train1`` 
``/media/RAIDONE/DATASETS/ARGO/only_center_camera/train2``
``/media/RAIDONE/DATASETS/ARGO/only_center_camera/train3``
``/media/RAIDONE/DATASETS/ARGO/only_center_camera/train4``

---

* Robotcar (oxford) 

from i7g4 ``/media/RAIDONE/DATASETS/oxford_img_bb``

---

* Lyft5

Downloaded file is ``train.tar`` from ``perception dataset``

/media/ballardini/7D3AD71E1EACC626/DATASET/JournalVersion/LYFT/

** PNG to MP4

Use ``generate.videos.bash``

---

* Pandaset 					3 zips in download
Downloaded 
``pandaset_pandaset_0.zip``
``pandaset_pandaset_1.zip``
``pandaset_pandaset_2.zip``

---

* NuScenes 				
US or ASIA should be just mirrors, even thought some compressed folders have different names.

v1.0-trainval01_blobs_camera.tgz
/media/ballardini/7D3AD71E1EACC626/DATASET/JournalVersion/NUSCENES/

---

* Waymo 

---

* Kaist

from the website, 

---


* ALCALA

Images from raw files are 1920x1200 - resize as needed.

** RAW to MP4
```
ffmpeg -f rawvideo -pixel_format bayer_rggb8 -video_size 1920x1200 -framerate 10 -i filename.raw -vf scale=640:-1 -c:v libx264 filename.mp4
```

** Extract PNG from RAW
```
ffmpeg -f rawvideo -pixel_format bayer_rggb8 -video_size 1920x1200 -framerate 10 -i filename.raw -vf scale=640:-1 folder/%010d.png
```

