The file kdtree_instance_to_point_cloud.py, once pointed to the harmonised/aligned labels from the cube_label_reassignment.py file, or from direct download from the data server, will generate a point cloud, of variable density which can be used for meshing directly or as part of the thaumato pipeline.

Sparser point clouds using larger radius values are more robust to errors in the underlying instance labels, but higher resolution and smaller radius values will make point clouds more similar to the underlying instance labels if they are high quality, resulting in meshes that more closely follow the structure.

The approach is highly parralelisable and should be fast enough for usage towards the autosegmentation prize.

Sparse point cloud<br>
<img width="576" alt="Screenshot 2024-09-30 at 7 43 09 AM" src="https://github.com/user-attachments/assets/18362c8f-a055-4e51-ad6c-acc1c668cdb9"><br>
Higher sample rate point cloud<br>
<img width="576" alt="Screenshot 2024-09-30 at 7 43 15 AM" src="https://github.com/user-attachments/assets/0a3f70a2-e6e5-411d-8c9b-d608061638ce"><br>
Dense point cloud<br>
<img width="576" alt="Screenshot 2024-09-30 at 7 43 28 AM" src="https://github.com/user-attachments/assets/9bd776a2-c511-4cc8-b00a-67bb31fd768a"><br>
All cross cube point clouds of manually labelled cubes<br>
<img width="486" alt="Screenshot 2024-09-30 at 5 28 56 AM" src="https://github.com/user-attachments/assets/1a1c69e2-e2c2-4f90-ab07-e452e669db6b"><br>
Point cloud instance groups<br>
<img width="368" alt="Screenshot 2024-09-27 at 2 53 21 PM" src="https://github.com/user-attachments/assets/dc07462d-ccba-498c-a880-1958e609187a"><br>
