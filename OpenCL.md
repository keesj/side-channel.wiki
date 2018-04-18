# Introduction

OpenCL is an API developed by the khronos group to describe and implement an open standard for parallel programing
Basic installation

To get opencl working you need to install the Open CL headers, tools and install one of more implemenations of the opencl runtime. Under ubuntu this boils down to installing a few packages
Packages to install for OpenCL development

| package            | Function
| --- | --- |
| opencl-headers     | OpenCL (Open Computing Language) C header files
| ocl-icd-opencl-dev | OpenCL development files(for linking)
| clinfo             | Command line tool to give information about installed opencl implementations |
| ocl-icd-libopencl1 | Generic OpenCL ICD Loader
| beignet-opencl-icd | OpenCL library for Intel GPUs
| oclgrind	       | OpenCL device simulator (for debugging)

# Checking the installation

After installing the packages it is possible to run clinfo and see the opencl capabilities by running clinfo and compile a simple demo.