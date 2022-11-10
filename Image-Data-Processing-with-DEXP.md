The images acquired with this multi-view light-sheet microscope are processed using [DEXP](https://github.com/royerlab/dexp).

The standard pre-processing pipeline before image analysis consists of fusing the different views of each individual time point and then deconvolving them*. These operations are repeated for each channel.

[This tutorial](https://royerlab.github.io/dexp/build/html/how_to_guides/processing_multi_view.html) provides a sample dataset from this microscope and the processing instructions.

<div align="center">
  <img src="https://user-images.githubusercontent.com/21022743/201188125-463def97-26a4-4450-8f73-3a8023fc1093.gif" alt="animated" />
  <p> Fusion example. Columns show camera 1 and camera 0 and rows light sheet 0 and 1.<p/>
</div>

* By deconvolving after fusion we violate some of the theoretical assumptions of deconvolution while reducing the processing time.