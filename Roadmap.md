
## Development Road Map

1. React Frontend
2. Python Fast Server for Computation Graph
3. Python Plugins/Nodes for image processing

## Design
Figma design docs [here](https://www.figma.com/file/D5pVSkC8vUVxhYQEUmcKeq/NodeStudio)

NodeTypes doc [here](https://docs.google.com/document/d/1SEqZLHW0yXofd9gq2IQnGChQt1Z0FTGz3HL3M5bqcRo/edit?usp=sharing)

## Planned/Completed Features
* [x] Create Compute Graph
* [x] Create Nodes from a List of Availables
* [X] Create Links between Nodes
* [x] Debug console (Terminal, Debug, Log)
* [x] API - Generate the displayed list of available nodes
* [ ] Read raw data
* [ ] Load UI file 
* [ ] Save/Load projects
* [ ] User Accounts (db)
* [x] Node Inspector with modifiable properties  
* [ ] Template adding nodes (custom python node)
* [ ] Template python backend (copy this type of thing)
* [x] Add error checking into Console (Improve that)
* [ ] Messaging system for telling user graph setup in wrong or incomplete
* [ ] Example of projects/graph 
* [ ] A way to tell type of data (number, vs 2D, vs 3D data)
* [ ] Node detail (hovering over a 'i')
* [ ] Cleanup / Auto-align / prettify 
* [ ] Integration of BART, Gadgetron, etc. (Third Party Software Packages of Nodes)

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