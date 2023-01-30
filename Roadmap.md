
## Development Road Map

1. React Frontend
2. Python Fast Server for Computation Graph
3. Python Plugins/Nodes for image processing

## Design
Figma design docs [here](https://www.figma.com/file/D5pVSkC8vUVxhYQEUmcKeq/NodeStudio)

NodeTypes doc [here](https://docs.google.com/document/d/1SEqZLHW0yXofd9gq2IQnGChQt1Z0FTGz3HL3M5bqcRo/edit?usp=sharing)

## Planned Features for IWOAI conference
- Michael 
* [x] File Structure - * [ ] Add support for metadata 
* [x] File Stucture - Update datatype to use DOSMA medical volume
* [x] File Structure - Flexiblity with multi dimensional data (GroupBy)
* [x] Create line graph from data 
* [ ] Create table graph from data 
* [ ] Graph data by Scatterplot
* [x] Make node support multi outputs
* [x] Image to show up on the node
* [ ] Check between nodes for dimensional (give message if wrong)
* [ ] Default value for text
* [ ] Message for links not set at run session 
* [ ] Display meta data for dicom/raw files
* [x] Create a skeleton component to grab data -> Create new API for data
* [ ] Ability to add notes / text
* [x] Line plot - Node
* [ ] Preview window for nodes - Minimap
* [ ] Tutorial - Walkthougth
* [ ] Help Section
* [ ] Export -> csv, dicom, rawdata, medical image, .np
* [x] Remove old display/file nodes
* [x] Check for complex data
* [x] Auto-download example data
* [ ] BugFix: Fix histogram data for raw data i.e. scientific notation
* [ ] SSFP phantom simulations
* [ ] Can set file name on loading data

- Zimu
* [ ] Dosma integration
* [ ] Fix recons with new 
* [ ] For algo, raise exceptions for invalid inputs/args
* [ ] Unsampling Node Fix 

- Yongqi & Yifei

* [ ] FileLoader 
* [ ] 3D Viewer - Adjust size for of the voxel 
* [ ] 3D Viewer - Contrast adjust adjustment
* [ ] 3D Viewer - Zoom In/Out 
* [ ] 3D Viewer - Overlay functionality 

## Planned/Completed Features
* [x] Create Compute Graph
* [x] Create Nodes from a List of Availables
* [X] Create Links between Nodes
* [x] Debug console (Terminal, Debug, Log)
* [x] API - Generate the displayed list of available nodes
* [x] Read raw data
* [ ] Load UI file 
* [x] Save/Load projects
* [ ] User Accounts (db)
* [x] Node Inspector with modifiable properties  
* [ ] Template adding nodes (custom python node)
* [ ] Template python backend (copy this type of thing)
* [x] Add error checking into Console (Improve that)
* [x] Messaging system for telling user graph setup in wrong or incomplete
* [x] Example of projects/graph 
* [ ] A way to tell type of data (number, vs 2D, vs 3D data)
* [ ] Node detail (hovering over a 'i')
* [ ] Cleanup / Auto-align / prettify 
* [ ] Integration of BART, Gadgetron, etc. (Third Party Software Packages of Nodes)
* [ ] Undo
* [ ] NodeStudio Hub

## Planned Supported Plugins/Nodes

> General
> * Linear, Nonlinear maps
> * Image Contrast
> * Image Mask - Shape, Threshold Masks

> MRI
> * Parallel Imaging - SENSE
> * Parallel Imaging - GRAPPA
> * Non-Cartesian Reconstruction
> * Compressed Sensing 
> * Coil Combination Algos
> * Super Resolution (Pete's work)
> * DESS 
> * QDESS

> Deep Learning
> * Semi-Automated Segmentation

> Simulations
> * SSFP Simulations