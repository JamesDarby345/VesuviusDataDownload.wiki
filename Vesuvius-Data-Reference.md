The purpose of this document is to be a quick reference document for all the scroll and fragment scan data, provide pertinent information such as the data size, and provide links to the location on dl.ash2text.org. It is designed to help you use the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo. Thus new contributors can quickly familiarize themselves with all the scan data, and obtain it quickly with minimal friction. It also provides a convenient reference for all contributors to this challenge so they can know how much space they will need for which data.<br><br>
PDF version available here: [Vesuvius Data Reference.pdf](https://github.com/JamesDarby345/VesuviusDataDownload/files/14481255/Vesuvius.Data.Reference.pdf)
### Notes:
Before proceeding, you must agree to the data license to be provided the [login for the data server](https://scrollprize.org/data) to be able to use the links, or download the data with your own scripts, or using the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo.

The following is an explanation of what the data is, and what it is used for, but more details about the data are available on the [data page](https://scrollprize.org/data) of the challenge website.

### Volumes & Masked Volumes
The Volumes are the stacked 2D .tif files, or the 'raw' data. This is the default way to download the data. They are best for 2D tasks where loading the entire face of the scroll at a time makes sense, like when using [Volume Cartographer](https://github.com/spacegaier/volume-cartographer). There are also masked versions of Scrolls 1 & 2, which use lossless lzw compression, thus taking less space (about 1/2 as much), but take longer to load into RAM due to the compression, negatively effecting responsiveness. Though there are ways around this

*The volumes can be downloaded either in their entirety, or by specifying a range of values for smaller downloads, with the download_volume_sx.py files located in the Scroll folders. More details on ranges are available in the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo README.md file.*

### Volume Grids
The Volume grids (only pre-provided for canonical scroll scans as of Feb 29 2024) are 500x500x500 cubes, which makes some operations easier, and downloading smaller portions easier. See [Vesuvius Build](https://github.com/spelufo/vesuvius-build) for more details on how they were made. They are probably the best form to use for developing auto-segmentation pipelines, and other applications that want to load local data in 3D space. @Spelufo provided volume grid mask .csv files for Scrolls 1 and 3 have  so you can just download the grids that actually have the scroll in them.

*The volume grids can be downloaded with the download_vol_grid_sx.py files. If the masked .csv is available I recommend you use that option when running the file.* 
#### .obj file to volume grid masks
I have also developed code to identify which volume cubes contain a segment from the .obj file, and create a .csv mask, so you can just download volume cubes that have a particular segment in them. This may be useful for getting training or testing data for auto-segmentation pipelines without downloading all the cubes. Details for how to use it are in the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo README.md file.

### Segments
Segments are what we hope to automate the creation of. Right now the segments represent intense manual human effort. They have a number of files, but the most important are the layers .tif stack, which is what ink detection models will do inference on, and the .obj file which specifies where the vertices, faces, and normals are in 3d space, useful as auto-segmentation training data. The tif stacks can also be used to train ink detection models, if you can label them. Labelling has been done by identifying 'crackle' signal that Casey discovered. More details available [here](https://caseyhandmer.wordpress.com/2023/08/05/reading-ancient-scrolls/).

<img width="200" alt="Casey Crackle Signal Example" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/ee975a7f-1795-4046-b0ca-ab2b98af15a6">

Human label-able Crackle signal example.

Volume Cartographer also has a whole flattening pipeline, and the details of how it works and all the files it creates and uses go beyond the scope of this document, but understanding what is going on may help make better auto-segmentation techniques. 

*The segment files can be downloaded with the download_segments_sx.py files in each Scroll folder.*

### ID Numbers
The ID is a date and number to uniquely identify a scroll scan folder and its data. Each .tif file in the folder is not uniquely named between scrolls, simply providing the z-axis coordinate, 00000.tif, 10000.tif etc. The masked volumes use the same ID for the folder as the volumes, as do the volume cubes, but the cubes are named differently as the name provides the y,x,z coordinates of where the cube is from. The first 4 fragments were not given ID's, while the later Fragment scans do have ID's. Essentially the folder structure, typically the id number, differentiates the .tif files as the .tif names are used to provide the z-axis information.

### Note on the reported file sizes
The file sizes are the reported size on disk from an APFS (Apple File System) formatted SSD. When you download the data, you may see slight variations in reported file size, but they will be usually lower. APFS adds additional file size for data integrity, journaling and metadata to enable Quality of Life features that other formats don't have, so take these sizes as approximate worst case bounds.

# Scrolls
The CT scan outputs of the scrolls that have been released, used for segmenting to make segments, flatten portions, that then ink detection models will detect ink on, so we can read the scrolls!!!

## 2019 Scans

# Scroll 1: PHerc Paris 4
<img src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/9577be58-3080-4607-b98f-c2bd6ef6b743" width=400><br>
**Scroll 1, 54keV, 7.91 um**<br>
---
[Volume](http://dl.ash2txt.org/full-scrolls/Scroll1.volpkg/volumes/20230205180739/),
[Volume Grid](http://dl.ash2txt.org/full-scrolls/Scroll1.volpkg/volume_grids/20230205180739/),
[Masked Volume](http://dl.ash2txt.org/full-scrolls/Scroll1.volpkg/volumes_masked/),
[Segments](http://dl.ash2txt.org/full-scrolls/Scroll1.volpkg/paths/)<br>
**ID:** 20230205180739<br>
**Volumes:**
  - Tif size: 135MB
  - Total Tifs: 14375
  - Total size: ~1.95TB

**Masked Volume Grids:**
  - Grid Tif size: 250 MB
  - Total grids: 3683
  - Total size: ~921 GB

**Masked Volumes:**
  - Tif size: 35-70MB
  - Total Tifs: 14375
  - Total size: ~990GB

# Scroll 2: PHerc Paris 3
<img src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/76390918-68a1-450f-8cec-4c712d782427" width=400><br>
**Scroll 2, 54keV, 7.91um**<br>
---
[Volume](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volumes/20230210143520/),
[Volume Grid](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volume_grids/20230210143520/),
[Masked Volumes](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volumes_masked/20230210143520/),
[Segments](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/paths/)<br>
**ID:** 20230210143520<br>
**Volumes:**
  - Tif size: 242MB
  - Total Tifs: 14427
  - Total size: ~3.5TB

**Volume Grids:**
  - Grid Tif size: 238MB
  - Total grids: 14616
  - Total size: ~3.5TB

**Masked Volumes:**
  - Tif size: 100-155MB
  - Total Tifs: 14427
  - Total size (approximate): ~2.2TB

**Scroll 2, 88keV, 7.91um**<br>
---
[Volume](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volumes/20230212125146/),
[Volume Grid](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volume_grids/20230212125146/),
[Volume Masked](http://dl.ash2txt.org/full-scrolls/Scroll2.volpkg/volumes_masked/20230212125146/)<br>
*\*Note that this is only a smaller slice of scroll 2*<br>
**ID:** 20230212125146<br>
**Volume:**
  - Tif size: 180MB
  - Total Tifs: 1609
  - Total size: ~290 GB

**Volume Grids:**
  - Grid Tif size: 238MB
  - Total grids: 1564
  - Total size: ~33GBB

**Masked Volumes:**
  - Tif size: 142-148MB
  - Total Tifs: 1609
  - Total size: ~240GB

## 2023 Scans

**2023 Datasets** **as of Feb 29 2024**<br>
![Screenshot 2024-02-29 at 4 14 49 PM](https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/d08dfa54-eac1-49b2-8013-a6846a58f82d)

From EduceLab Herculaneum Scroll Data (2023) [Info Sheet](https://drive.google.com/file/d/1I6JNrR6A9pMdANbn6uAuXbcDNwjk8qZ2/view)
*EduceLab Doc Version 8 (12/15/23)*

# Scroll 3: PHerc 332
<img src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a7568fa9-f365-43f3-8e68-303cd29abcb2" width=200><br>

**PHerc 332, 53 keV, 3.24 um (canonical)**
---
<br>[Volume](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/volumes/20231027191953/),
[Volume Grids](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/volume_grids/20231027191953/),
[Segments](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/paths/)<br>
**ID:** 20231027191953<br>
**Volume:**
  - Tif size: 177MB
  - Total tifs: 22940
  - Total size: ~4TB

**Masked Volume Grid:**
  - Grid Tif size: 253MB
  - Total masked grids: 7600
  - Total masked size: ~1.93TB

**PHerc 332, 53 keV, 7.91 um**
---
<br>[Volume](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/volumes/20231117143551/),
[transform](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/transforms/20231027191953-to-20231117143551.json)<br>
**ID:** 20231117143551<br>
Tif size: 24MB<br>
Total Tifs: 9777<br>
Total Size: ~235GB

**PHerc 332, 70 keV, 3.24 um**
---
<br>[Volume](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/volumes/20231201141544/),
[transform](http://dl.ash2txt.org/full-scrolls/PHerc0332.volpkg/transforms/20231027191953-to-20231201141544.json)<br>
**ID:** 20231201141544<br>
Tif size: 177MB<br>
Total Tifs: 22931<br>
Total size: ~4TB

# Scroll 4: PHerc 1667
<img src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/538a4a5e-8b3a-4bcf-b6c9-5cc5024699d9" width=300><br>

**PHerc 1667, 88 keV, 3.24 um (canonical)**
---
<br>[Volume](http://dl.ash2txt.org/full-scrolls/PHerc1667.volpkg/volumes/20231107190228/),
[Volume Grids](http://dl.ash2txt.org/full-scrolls/PHerc1667.volpkg/volume_grids/20231107190228/),
[Segments](http://dl.ash2txt.org/full-scrolls/PHerc1667.volpkg/paths/)<br>
**ID:** 20231107190228<br>
**Volume:**
  - Tif Size: 129MB
  - Total Tifs: 26390
  - Total Size: ~3.4TB

**Volume Grid:**
  - Grid Tif size: 250MB
  - Total Grids: 14416
  - Total size: ~3.4TB

**PHerc 1667, 53 keV, 7.91 um**
---
<br>[Volume](http://dl.ash2txt.org/full-scrolls/PHerc1667.volpkg/volumes/20231117161658/),
[transform](http://dl.ash2txt.org/full-scrolls/PHerc1667.volpkg/transforms/20231107190228-to-20231117161658.json)<br>
**ID:** 20231117161658<br>
Tif size: 23MB<br>
Total Tifs: 11173<br>
Total Size: ~257GB


# Fragments
Small pieces of scroll that are broken off that have been scanned, allowing us to use them as ground truth as the surface level ink is visible to the naked eye, or if not, infrared cameras. The fragments have .tif stacks, like the segments from the scrolls, for the surface volume, and an ink_label.png which has been aligned to the scan to serve as a label.

# Fragment 1: PHerc Paris 2 Fr47<br>
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/ccd287c3-e40e-4ec7-882e-0c96aded5779 width=200><br>
**Fragment 1, 54keV, 3.2um**
---
[Surface Volume](http://dl.ash2txt.org/fragments/Frag1.volpkg/working/54keV_exposed_surface/surface_volume/)<br>
Tif size: 119MB<br>
Total size: ~7.8GB

# Fragment 2: Pherc Paris 2 Fr 143
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/cfb1a29a-edc5-4e7c-a6af-4dc5466ec064 width=200><br>
**Fragment 2, 54keV, 3.2um**
---
[Surface Volume](http://dl.ash2txt.org/fragments/Frag2.volpkg/working/54keV_exposed_surface/surface_volume/)<br>
Tif size: 294MB<br>
Total size: ~19.4GB

# Fragment 3: PHerc Paris 1 Fr 34
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/cbccbdac-d5b8-4584-8670-e9ecbfb7049d width=200><br>
**Fragment 3, 54keV, 3.2um**
---
[Surface Volume](http://dl.ash2txt.org/fragments/Frag3.volpkg/working/54keV_exposed_surface/surface_volume/)<br>
Tif size: 85MB<br>
Total size: ~5.6GB

# Fragment 4: Pherc Paris 1 Fr 39
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/50f4780c-3e0a-4160-8a76-bdf5561481d6 width=200><br>
**Fragment 4, 54keV, 3.2um**
---
[Surface Volume](http://dl.ash2txt.org/fragments/Frag4.volpkg/working/54keV_exposed_surface/PHercParis1Fr39_54keV_surface_volume/)<br>
Tif Size: 136MB<br>
Total Size: ~9GB

# Fragment 5: PHerc 1667 Cr 1 Fr 3
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a6a303ae-6d9a-4480-9fd6-169ab71cea43 width=200><br>
**PHerc 1667, Cr. 1, Fr. 3, 70 keV, 3.24 um (canonical)**
---
[Surface Volume](http://dl.ash2txt.org/fragments/PHerc1667Cr01Fr03.volpkg/working/PHerc1667Cr01Fr03_70keV_3.24um/surface_processing/surface_volume/),[Volume](http://dl.ash2txt.org/fragments/PHerc1667Cr01Fr03.volpkg/volumes/20231121133215/)<br>
**ID:** 20231121133215<br>
**Surface Volume:**
  - Tif Size: 67MB
  - Total size: ~4.4GB

**Volume:**
  - Tif size: 12.4MB, Surface:64MB
  - Total Tifs: 7009
  - Total Size: ~87GB

**PHerc 1667, Cr. 1, Fr. 3, 70 keV, 7.91 um**
---
[Volume](http://dl.ash2txt.org/fragments/PHerc1667Cr01Fr03.volpkg/volumes/20231130111236/), [transform](http://dl.ash2txt.org/fragments/PHerc1667Cr01Fr03.volpkg/transforms/20231121133215-to-20231130111236.json)<br>
**ID:** 20231130111236<br>
Tif size: 2.7MB<br>
Total Tifs: 3130<br>
Total Size: ~8.5GB

# Fragment 6: PHerc 51 Cr 4 Fr 48
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a38f0103-fa9a-4902-9054-7228e29853ac width=200><br>
**PHerc 51, Cr. 4, Fr. 8, 53 keV, 3.24 um (canonical)**
---
[Surface Volume](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/working/PHerc0051Cr04Fr08_53keV_3.24um/surface_processing/surface_volume/),[Volume](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/volumes/20231121152933/)<br>
**ID:** 20231121152933<br>
**Surface Volume:**
  - Tif size: 118MB
  - Total size: ~7.8GB

**Volume:**
  - Tif size: 28.8MB
  - Total Tifs: 8854
  - Total size: ~256GB

**PHerc 51, Cr. 4, Fr. 8, 53 keV, 7.91 um**
---
[Volume](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/volumes/20231130112027/), [transform](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/transforms/20231121152933-to-20231130112027.json)<br>
**ID:** 20231130112027<br>
TIF size: 5.8MB<br>
Total Tifs: 3682<br>
Total size: ~21.4GB

**PHerc 51, Cr. 4, Fr. 8, 70 keV, 3.24 um**
---
[Volume](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/volumes/20231201120546/), [transform](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/transforms/20231121152933-to-20231201120546.json)<br>
**ID:** 20231201120546<br>
Tif size: 28.5MB<br>
Total Tifs: 8854<br>
Total Size: ~253GB

**PHerc 51, Cr. 4, Fr. 8, 88 keV, 3.24 um**
---
[Volume](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/volumes/20231201112849/), [transform](http://dl.ash2txt.org/fragments/PHerc0051Cr04Fr08.volpkg/transforms/20231121152933-to-20231201112849.json)<br>
**ID:** 20231201112849<br>
Tif size: 28.5MB<br>
Total Tifs: 8854<br>
Total Size: ~253GB