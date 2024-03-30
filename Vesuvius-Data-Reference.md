# Purpose
The purpose of this document is to be a quick reference document for all the scroll and fragment scan data, provide pertinent information such as the data size, and provide links to the location on dl.ash2text.org. It is designed to help you use the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo. Thus new contributors can quickly familiarize themselves with all the scan data, and obtain it quickly with minimal friction. It also provides a convenient reference for all contributors to this challenge so they can know how much space they will need for which data.<br>

## Important: Before beginning
Before proceeding, you must agree to the data license to be provided the [login for the data server](https://scrollprize.org/data) to be able to use the links, or download the data with your own scripts, or using the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo.

# Table of Contents
**[Explanation of data](#explanation-of-data)**
  - Explains the different forms of the Vesuvius scan data and some of their use cases
  - Currently includes discussion of:
      - [Volumes and Masked Volumes](#volumes-and-masked-volumes)
      - [Volume Grids](#volume-grids)
         - [obj file to volume grid mask](#obj-file-to-volume-grid-masks)
      - [Segments](#segments)
      - [Fragments](#fragments)
      - [tif vs png vs jpg](#tif-vs-png-vs-jpg)
      - [ID numbers](#id-numbers)

**[What community created tools do what](#what-community-created-tools-do-what)**
  - A brief discussion with links to a small subset of the community created tools & projects for different use cases
  - Includes the data form the tools work with, or work best with.

**[Scrolls](#scrolls)**
  - Provides a quick reference for what the data size, resolution, keV, links & id is of the Scroll scans.

**[Fragments](#fragments)**
  - Provides a quick reference for what the data size, resolution, keV, links & id is of the Fragment scans.

# Explanation of data

The following is an explanation of what the data is, and what it is used for, but more details about the data are available on the [data page](https://scrollprize.org/data) of the challenge website.

## Volumes and Masked Volumes
The Volumes are the stacked 2D .tif files, or the 'raw' data. This is the default way to download the data. They are called volumes, because each pixel in the image actually represents a value from 3D space from the CT scan, so it is actually called a voxel! Each pixel in the volume is representing a part of the scroll a specified number of um (micrometers) wide, tall, and deep. We just represent this as a 2D image pixel. Each Scan has the um resolution used detailed below in the Scroll section. They are best for 2D tasks where loading the entire 'face' of the scroll at a time makes sense, like when using [Volume Cartographer](https://github.com/spacegaier/volume-cartographer). There are also masked versions of Scrolls 1 & 2, which use lossless lzw compression, thus taking less space (about 1/2 as much), but take longer to load into RAM due to the compression, negatively effecting responsiveness. 

Here are examples of a volume, and a masked volume from scroll 1.<br>
<img width="300" alt="Screenshot 2024-03-04 at 8 17 07 AM" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/a3b4b8d2-e8ea-444b-9171-f8ccc584cfde">
<img width="300" alt="Screenshot 2024-03-04 at 8 13 11 AM" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/4063a9db-c952-452b-bb19-e4caf852115f">


*The volumes can be downloaded either in their entirety, or by specifying a range of values for smaller downloads, with the download_volume_sx.py files located in the Scroll folders. More details on ranges are available in the [Vesuvius Data Download](https://github.com/JamesDarby345/VesuviusDataDownload) github repo README.md file.*

## Volume Grids
The Volume grids (only pre-provided for canonical scroll scans as of Feb 29 2024) are 500x500x500 cubes, which makes some operations easier, and downloading smaller portions easier. See [Vesuvius Build](https://github.com/spelufo/vesuvius-build) for more details on how they were made. They are probably the best form to use for developing auto-segmentation pipelines, and other applications that want to load local data in 3D space. @Spelufo provided volume grid mask .csv files for Scrolls 1 and 3 have  so you can just download the grids that actually have the scroll in them.

*The volume grids can be downloaded with the download_vol_grid_sx.py files. If the masked .csv is available I recommend you use that option when running the file.* 
### .obj file to volume grid mask
I have also developed code and included in this repo to identify which volume cubes contain a segment from the .obj file, and create a .csv mask, so you can just download volume cubes that have a particular segment in them. This may be useful for getting training or testing data for auto-segmentation pipelines without downloading all the cubes. To use it, download the .obj file for a segment (you can get a .obj either individually by clicking the file in the dl.ash2txt.org, or specifying obj when downloading a segment and its layers with the segment download scripts with this repo). Then in the Volume_Cube_Masks folder of this repo, open the obj_to_cube_mask.py file, and edit teh file_path to point to the .obj file. Then run obj_to_cube_mask.py. It will create a .csv file called {segment_id}_grid_mask.csv ex: 20231210121321_gird_mask.csv. Then in the download_vol_grids_sx.py file for the scroll the segment is from, edit the mask_csv_file variable to point to this newly created csv mask. Then run the download_vol_grids_sx.py file, specifying masked when asked in the command line. Now you will just download a smaller subset of the volume grids that contain the segment. The csv provides the x,y,z coordinates of the 500x500x500 voxel volume grids that contain vertices from the segment .obj file.

_Note that this was only test on Scroll 1, if the coordinates are different on the other scrolls, it may not produce the correct mask, I will get around to testing this eventually, but if you run into an issue, let me know with a github issue or a message on discord, im @james darby on the Vesuvius Server_

## Segments
Segments are what we hope to automate the creation of. They are virtually unrolled and flatten sections, or segments, of the scrolls from the Volumes. Right now the segments represent intense manual human effort. They have a number of files, but the most important are the layers .tif stack, which is what ink detection models will do inference on.

<img width="300" alt="Screenshot 2024-03-04 at 8 27 35 AM" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/dca56d2b-0127-483c-bac8-27895d04f149">
<img width="300" alt="Screenshot 2024-03-04 at 8 41 35 AM" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/d12f081e-9d86-4283-a4a3-7373a6e4730a">

To the left is an example of a unified flattened segment (made from the .tif stack) of segment 20231210121321 from Scroll 1, one of the segments that was part of the 2023 Grand Prize. To the right is an example of the 2023 Grand Prize Ink Detection model output on that segment. (Note that the model uses the .tif stack, not the unified flattened segment shown above)

_I ran the GP Ink Detection TimeSFormer Model on a number of segments from Scroll 1, the scroll that it is known to work on. I have made the full res files available in a google drive folder within the Vesuvius Challenge discord server. NOTE: you must agree to the [data agreement](https://docs.google.com/forms/d/e/1FAIpQLSf2lCOCwnO1xo0bc1QdlL0a034Uoe7zyjYBY2k33ZHslHE38Q/viewform) to access these outputs, and the server. Here is the discord server [message link](https://discord.com/channels/1079907749569237093/1207815125105639464/1214230203602042921)._

The tif stacks can also be used to train ink detection models, if you can label them. 


One form of labelling that has been done by identifying 'crackle' signal that Casey discovered. More details available [here](https://caseyhandmer.wordpress.com/2023/08/05/reading-ancient-scrolls/).

<img width="200" alt="Casey Crackle Signal Example" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/ee975a7f-1795-4046-b0ca-ab2b98af15a6">

Human label-able Crackle signal example.

Another other important segment file type is the .obj files, which specifies where the vertices, faces, and normals are in 3d space, useful as auto-segmentation training data. The .obj files are created while segmenting with Volume Cartographer, Khartes, or perhaps your own auto-segmentation tool! To help show intuitively what the .obj files are, Khartes can load the .obj files and display them on the scroll data as shown below:

<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/d4e277fe-a575-440e-b53f-61fc6eda42a1 width=500>

The dots are vertices that happen to land exactly on the shown planes, and the white lines are the faces that are connected between vertices that don't land on the shown, x, y and z planes in that view.

The .obj files, along with other file types, allow for flattening of the vertices into the nice flat segments shown previously.Volume Cartographer also has a whole flattening pipeline, and the details of how it works and all the files it creates and uses go beyond the scope of this document, but understanding what is going on may help make better auto-segmentation techniques. 

*The segment files can be downloaded with the download_segments_sx.py files in each Scroll folder.*

## Fragments
The fragments are pieces of Herculaneum scrolls that have fell off, so we can see the ink on the surface with our eyes, or even better with an infrared camera. The fragment data for this challenge was scanned just like the scrolls, but typically at a higher resolution. The fragments also have volumes like the scroll volumes, but much more importantly, they also have surface volumes. The surface volumes are much smaller subset of files that are just the layers of, and around the surface. Once again these are in a .tif image stack, just like the segments The surface was also imaged with an ir camera, creating a binarized ink label that was painstakingly aligned with the scan to provide the only solid, truly verifiable ground truth data of ink on papyrus we have.

<img width=250 alt="ir image" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/678cf47f-50ea-4e2a-91fb-a0b511679028>
<img width=250 alt="inklabel" src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/c9276b43-5b81-4b95-8c07-1a7bf2f593e0>
<img width="250" alt="result surface volume" src="https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/eaf1b031-561c-4565-a98a-d7f73bee02c7">

From left to right we have the Infrared (ir) camera image of the surface, the binarized ink label from the ir image, and the unified surface volume result.  

The Fragments and their accompanying files are primarily useful for training and verifying Machine Learning ink detection models.

_The fragments can be downloaded using the download_fragment_fx.py files in each fragment folder._

## tif vs png vs jpg
Before going over tif vs png vs jpg, ill quickly clarify what 8-bit vs 16-bit image precision is.
### Image precision
The bit number is how many bits are assigned to each pixel to store color depth information. 8-bit stores values from 0 to 255, while 16 bit stores values from 0 to 65536. This adds increased precision, but doubles the image file size. This extra precision may or may not be useful for ink detection applications, as the 2023 gp model only used a precision of 0-200 for color depth. 

### format pros and cons
The data in its original form is 16-bit precision .tif files, which are lossless, meaning resaving them over and over won't introduce any compression artifacts, and contain as much of the original CT scan data fidelity as possible. The .tif files are also large, very large. The .tif file format also allows for images to be stacked in single files, as used in the volume grids, which other formats like .png and .jpg don't support. The full .tif files would allow for the most confident predictions as no information could be lost if using this format, but you then have to deal with GB's & TB's of data.

The .png format is also lossless, supports 16-bit and 8-bit color depth and are usually smaller than .tif files as .png uses lossless compression. Though .tif files can be losslessly compressed, with schemes such as lzw, but that usually means the .tif files take longer to read, affecting usability in real time applications like Volume Cartographer and increasing I/O load times in general. 

The .jpg format only supports 8-bit depth, and is much smaller than .tif and .png files. This is because it uses lossy compression and is not lossless. This means that each time a .jpg file is saved, it could be introducing compression artifacts that could mess with ink signal in the worst case. But from the experience of those training and running ink detection models so far, using .jpg files seem to not cause much of an effect. Though it would be un-advisable to use them for an application where you read, change and resave them a lot as they could slowly degrade.

### My opinion on data formats
The 90-95% data size compression of .jpg files reduces the friction of using the data considerably, increasing accessibility drastically, and allowing for faster iteration and improvement of tools & techniques. The potential risk is that the compression could remove some faint signal hidden in the 16-bit depth, or compression artifacts cause some sort of hallucination and misreadings. Thus in my opinion providing the .jpg format for tools to be developed and iterated upon makes sense for the faster iteration cycles it allows and ease of use. But final products that require our highest possible confidence that they are as close to the truth as possible should  be done on the full .tif data with only lossless compression techniques applied. Perhaps the Vesuvius team will provide some guidance on what they will accept for submissions in the future. 

_you can copy and convert .tif /layers /volumes and /masked_volumes directories to png or jpg files with the parallel_tif_to_jpg_or_png.py file in the Utilities directory of this repo. The file is parallelized and thus comparatively fast, can be pointed at a root folder and will find all the /layers /volumes and /masked_volumes subdirectories, and is interruptible. See the comment in the file itself for how to use._ 

## ID Numbers
The ID is a date and number to uniquely identify a scroll scan folder and its data. Each .tif file in the folder is not uniquely named between scrolls, simply providing the z-axis coordinate, 00000.tif, 10000.tif etc. The masked volumes use the same ID for the folder as the volumes, as do the volume cubes, but the cubes are named differently as the name provides the y,x,z coordinates of where the cube is from. The first 4 fragments were not given ID's, while the later Fragment scans do have ID's. Essentially the folder structure, typically the id number, differentiates the .tif files as the .tif names are used to provide the z-axis information.
<img src=https://github.com/JamesDarby345/VesuviusDataDownload/assets/49734270/f89ebbfb-e66b-40fa-8512-6409d4e8e110 width=800>

# What community created tools do what
Updated March 4th 2024
## Volume Cartographer 
Volume Cartographer (VC) is the best tool for 2D segmentation & flattening tools
  - Works best with the unmasked volumes
  - Up to date tutorial by @Bruiness will be up on the website soon
  - Many community improvements have transformed this tool from the one described in the old tutorials, & it was the main driver behind the currently available segments, including the ones that won the 2023 Grand Prize. 
  - @djosey and @Hari Seldon on the discord are some of the expert users of this tool and you can direct additional questions to them. 
## Khartes
[Khartes](https://github.com/KhartesViewer/khartes)  is best tool for trickier segmentation where a 3D perspective can help & viewing the data real time with ome-ZARR & .obj file display
  - Khartes is the most flexible software in terms of data it accepts, able to work with the volumes masked or unmasked, the volume grids & load in the .obj files. But it works best with ome-ZARR files. An ome-ZARR essentially chunks the data intelligently so your computer knows how to load it faster and at the appropriate resolution. They are not on the data server as of march 4th 2024, but can be created from the volumes (ideally the masked volumes for Scrolls 1 & 2) from [this repo](https://github.com/KhartesViewer/scroll2zarr).
  - Its current use case for segmentation is to refine & improve labels created with Volume Cartographer.
  - The main limiting factor of the segmentation in Khartes is that it can only work with points varying in 2 axis, meaning segments that curve into themselves have to be done in multiple attempts.
  - The Khartes repo also has extensive documentation, and the maintainer @KhartesChuck on discord has been very responsive. 
## ThaumatoAnaklyptor
[ThaumatoAnaklyptor](https://github.com/schillij95/ThaumatoAnakalyptor) (or thaumo for short) from @RICHI is the current best open sourced auto segmentation approach as of March 4th 2024 
  - It is rather technical, and computationally heavy (for now) but the most promising (& exciting!) approach that is public. 
  - If you are up for running (& hopefully improving) it, the volume grids work best with it. 

# Scrolls
The CT scan outputs of the scrolls that have been released, used for segmenting to make segments, flatten portions, that then ink detection models will detect ink on, so we can read the scrolls!!!

#### Note on the reported file sizes
The file sizes are the reported size on disk from an APFS (Apple File System) formatted SSD. When you download the data, you may see slight variations in reported file size, but they will usually be lower. APFS adds additional file size for data integrity, journaling and metadata to enable Quality of Life features that other formats don't have, and reports Bytes with base-10 prefixes, instead of base-2 prefixes, so take these sizes as approximate worst case bounds.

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
  - Total size: ~993GB
  - Updates size soon to be: ~964GB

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
  - Total grids: 12880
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
  - Total grids: 1056
  - Total size: ~251 GB

**Masked Volumes:**
  - Tif size: 142-148MB
  - Total Tifs: 1609
  - Total size: ~240 GB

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

# Fragment 1: PHerc Paris 2 Fr47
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