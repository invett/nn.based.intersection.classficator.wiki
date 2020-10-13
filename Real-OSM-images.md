To generate the REAL OSM (from kitti)

```
NEEDED:
	/home/ballardini/alvaro_ws

cat spintina.bash
roscd
cd
cd alvaro_ws/devel/
source setup.bash
roscd road_intersection_detector/launch/multilaunch/
rostopic pub /kitti_player/synch std_msgs/Bool "data: true"

1. create folder /tmp/GT 
2. the PYTHON script that creates the png's is particle_filter.py
3. execute the modified launch script below, changing the map/sequence. 
	roslaunch alvaro_BASE_process.launch
4. send "spintina" with 
	rostopic pub /kitti_player/synch std_msgs/Bool "data: true"

2011_09_30_drive_0018_sync
2011_09_30_drive_0020_sync
2011_09_30_drive_0027_sync
2011_09_30_drive_0028_sync
2011_09_30_drive_0033_sync
2011_09_30_drive_0034_sync
2011_10_03_drive_0027_sync
2011_10_03_drive_0034_sync

you need the OXTS from the KITTI DATASET inside 
/home/ballardini/alvaro_ws/src/kitti_player/dataset

these files were retrieved from 
sftp://iralab@i7g4.ira.disco.unimib.it/media/RAIDONE/DATASETS/KITTI/RESIDENTIAL

to change the filenames

 for i in $( ls *.png ); do alvaroFilename=`echo $i | cut -d '_' -f 2 ` ; mv $i 00000$alvaroFilename; done
```