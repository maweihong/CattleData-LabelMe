
# CattleData-LabelMe: A Multimodal Beef Cattle Dataset with Segmentation Annotations

## Dataset Overview

The CattleData-LabelMe dataset consists of two main components, `CattleData` and `Labelme`, accompanied by a metadata and body weight record file (`weights.csv`).

- **`weights.csv`**: A metadata file containing frame-level and animal-level information, including unique animal identifiers, acquisition dates, cattle breeds, and ground-truth body weights measured using an electronic weighing scale.

- **`CattleData/`**: A collection of original multimodal data acquired from an overhead viewpoint in a beef cattle housing environment. It includes RGB images, depth maps (both raw and depth-to-color (D2C) registered depth data), 3D point clouds, and associated mapping data. The dataset comprises 108 beef cattle, with five valid image frames acquired per animal, yielding a total of 540 RGB-D image pairs.

- **`Labelme/`**: A collection of manually annotated polygons delineating cattle body regions and contours in top-view RGB images. The annotations are stored in the LabelMe JSON format, with `cow` as the segmentation class label.

## Full Dataset Download

The complete CattleData-LabelMe dataset is publicly available through the Internet Archive.

- **Dataset homepage:** [CattleData-LabelMe](https://archive.org/details/cattledata-labelme)

- **Direct download:** [Download the Full Dataset](https://archive.org/download/cattledata-labelme/CattleData-Labelme.zip)

After downloading, please extract the dataset while preserving its original directory structure to ensure correct correspondence between multimodal data, segmentation annotations, and body weight records.

## Dataset Structure

```text
CattleData-Labelme/
├── weights.csv
├── Labelme/
│   ├── C20260610-A-002_F01_top_rgb.json
│   └── ...
└── CattleData/
    └── 20260610/
        └── session_A/
            └── C20260610-A-002/
                ├── meta.json
                └── top/
                    ├── depth/
                    │   ├── d2c/        (Aligned depth data)
                    │   └── raw/        (Raw depth data)
                    ├── mapping/        (Mapping data)
                    ├── pointcloud/     (3D point clouds)
                    ├── preview/        (Preview images)
                    └── rgb/            (RGB images)
```

### Directory Structure Description

- **`Labelme/`**: Contains segmentation annotations in LabelMe JSON format. Each annotation file shares the same base filename as its corresponding RGB image in the `rgb/` directory.

- **`CattleData/`**: Contains the original multimodal data organized by acquisition date, acquisition session, and animal identifier.

- **`20260610/`**: Represents the data acquisition date in `YYYYMMDD` format (e.g., June 10, 2026).

- **`session_A/`**: Represents a specific data acquisition session or experimental setting.

- **`C20260610-A-002/`**: Represents an animal-specific data directory. The `meta.json` file contains the associated acquisition metadata.

- **`top/`**: Contains multimodal data acquired from a top-view (overhead) perspective.

- **`depth/`**: Contains depth data organized into two subdirectories: `raw/` for original depth data and `d2c/` for depth-to-color (D2C) registered depth data. These subdirectories contain NumPy arrays and corresponding visualization images.

- **`mapping/`**: Contains associated mapping data.

- **`pointcloud/`**: Contains 3D point cloud data.

- **`preview/`**: Contains preview images for visual inspection.

- **`rgb/`**: Contains RGB images stored in PNG (`.png`) format.

## Segmentation Annotation Format

The segmentation annotations follow the LabelMe JSON format.

- **`label`**: Segmentation class label (`cow`).
- **`points`**: Polygon vertex coordinates `[x, y]` in the image pixel coordinate system.

The annotation class `cow` is used as a segmentation category and does not indicate the sex of the animal.

## Body Weight Records and Data Fields

The `weights.csv` file contains the following fields:

| Field | Description |
| :--- | :--- |
| `frame_uid` | Unique identifier for each image frame (e.g., `C20260610-A-002_F01`). |
| `cattle_id` | Unique identifier for each individual animal (e.g., `C20260610-A-002`). |
| `frame_no` | Frame index for each animal, ranging from 1 to 5. |
| `date` | Data acquisition date. |
| `breed` | Breed of the individual animal. |
| `weight_kg` | Ground-truth body weight measured using an electronic weighing scale, expressed in kilograms (kg). |

## Beef Cattle Breed Composition and Body Weight Distribution

- **Body weight range:** 310–605 kg.
- **Mean body weight:** 421.49 kg.
- **Number of animals:** 108.
- **Number of RGB-D image pairs:** 540.

**Breed composition:**

| Breed | Number of animals | Number of image frames |
| :--- | :---: | :---: |
| Simmental | 101 | 505 |
| Angus | 6 | 30 |
| Limousin | 1 | 5 |
| **Total** | **108** | **540** |

## Usage Instructions

1. Download and extract the dataset while preserving its original directory structure. The image files can then be loaded using standard image processing libraries.

2. Use the LabelMe annotation tool to open the corresponding JSON files and visualize the polygon-based segmentation annotations.

3. The RGB images, depth maps, and 3D point clouds can be used individually or jointly for downstream research tasks, including three-dimensional reconstruction, body weight estimation, body dimension measurement, and cattle body segmentation.

## Data Sharing and Citation

The CattleData-LabelMe dataset is made publicly available to the global research community to facilitate research in computer vision, machine learning, deep learning, multimodal data analysis, animal phenotyping, precision livestock farming, and related fields.

Researchers using this dataset are requested to cite the dataset and its associated academic publication.

Please refer to the Internet Archive dataset page for the applicable licensing information.

## Important Notes

1. All images in the `rgb/` directory are RGB images with a resolution of 1920 × 1080 pixels.

2. Each annotation file shares the same base filename as its corresponding RGB image, enabling straightforward file pairing.

3. The dataset comprises multimodal data collected from 108 beef cattle, with five valid image frames per animal, yielding a total of 540 RGB-D image pairs.

4. To prevent animal-level data leakage, all image frames from the same animal should be assigned to the same subset or cross-validation fold during dataset partitioning.
