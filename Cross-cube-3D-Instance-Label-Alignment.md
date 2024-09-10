## Purpose:
To synchronize the volumetric label value of the same sheet across cubes. This will make running larger context experiments easier as the same sheet across different cubes will have the same value.

## Results:
<img width="611" alt="Screenshot 2024-09-10 at 2 06 40 PM" src="https://github.com/user-attachments/assets/cb71af33-5555-402b-852a-a40b25795cd3"> <br>Before script, each cube uses different label values.<br>

<img width="611" alt="Screenshot 2024-09-10 at 2 07 32 PM" src="https://github.com/user-attachments/assets/a8e7ba39-cbcb-4c19-a93e-e505224846ed"> <img width="486" alt="Screenshot 2024-09-09 at 10 53 30 AM" src="https://github.com/user-attachments/assets/71b181d3-55cd-4f05-8a4f-c03ca40ee43c"><br>Examples after the script was run, labels that represent the same sheet across cubes are the same value.<br>

## How to Use cube_label_reassignment.py:
This script is used to relabel volumetric cube labels so that the same sheets have consistent label values across different cubes.<br>
Usage: ```python cube_label_reassignment.py [options]```

## Command Line Arguments
| Argument | Description |
|----------|-------------|
| --vis | Enable visualization for testing purposes. |
| --cube-size CUBE_SIZE | Set the cube size (default: 256). |
| --input-path INPUT_PATH | Specify the path to the directory containing mask files. |
| --output-path OUTPUT_PATH | (Optional) Specify the path to save relabeled mask files. |
| --overwrite | Overwrite existing files instead of appending _relabeled_mask to filenames. |
| --no-filter | Skip running filter_and_reassign_labels before relabeling. |
| --half-winding-plane PLANE | Specify the half-winding plane (e.g., "x:4048"). |
## Detailed Argument Descriptions
--vis: When enabled, this flag activates visualization features for testing and debugging purposes.<br>
--cube-size: Sets the size of the cubes being processed. Default is 256.<br>
--input-path: Specifies the directory containing the mask files to be processed. If not provided, the script uses a default path.<br>
--output-path: Optionally specifies a directory to save the relabeled mask files. If not provided, the output will be saved in the same directory as the input files.<br>
--overwrite: When this flag is set, the script will overwrite existing files instead of creating new files with _relabeled_mask appended to the filename.<br>
--no-filter: By default, the script runs filter_and_reassign_labels on the input files before relabeling. This flag skips that step.<br>
--half-winding-plane: Specifies a plane to divide the volume, preventing labels from connecting across this plane. Format is "axis:value" (e.g., "x:4048").<br>

### Notes
The script processes NRRD files with the _mask.nrrd suffix in the input directory.<br>
By default, it runs filter_and_reassign_labels on the input files before relabeling.<br>
The script uses parallel processing to speed up the relabeling process.<br>
Errors encountered during processing will be displayed at the end of the script execution.<br>

If the cubes start to form a complete winding, since a scroll is one sheet in reality, this could end up assigning the same label value to each winding which isnt useful. The half winding plane doesnt allow labels to be considered connecting across it if it is used. <br>
Ex: <br>
<img width="350" alt="Screenshot 2024-09-10 at 6 28 16 AM" src="https://github.com/user-attachments/assets/d702b8c9-761b-4e52-b842-1050fe3c3ca1"><br>

A potential 'failure' case is when a single sheet has two separate pieces in one cube but is connected in another, resulting in 2 different label values still being used in the cube with 2 pieces. I decided to just leave it as is.<br>
Ex:<br>
<img width="486" alt="Screenshot 2024-09-09 at 1 07 14 PM" src="https://github.com/user-attachments/assets/d3a875b0-e648-489d-ba1d-6ee60191e074">

### Steps
The main script compares the adjacent faces of all the *_mask.nrrd cubes in the input directory, and assigns the pairs that overlap, and overlap the most to the same label group, which represents a sheet. The datas structure has the group number, and each entry has the cube zyx value and label value for that cube that belongs in that group. This allows for a memory efficient, and scalable representation of the required information. Each cube is relabelled using this map and saved in parallel. 

If the no filter flag isnt passed it also removes small disconnected objects from the labels and fixes any erroneous nrrd headers. This step takes awhile (~90 seconds on 60 cubes on M2 macbook pro) but only needs to be run once.

