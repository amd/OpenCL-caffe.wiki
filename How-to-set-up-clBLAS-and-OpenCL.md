#install OpenCL driver
Visit AMD official website and download the package for your hardware and system. The website provides manual selection process of driver by providing information of your system.
http://support.amd.com/en-us/download
#install OpenCL APPSDK
Visit AMD official website and download the package for your system (linux 32-bit or 64-bit system).
http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/#appsdkdownloads
#install clBLAS
https://github.com/clMathLibraries/clBLAS
following the instructions on the wiki page of clBLAS: https://github.com/clMathLibraries/clBLAS/wiki

Build latest private clBLAS via cmake on AMD Hawaii GPUs
1. cmake -DOCL_VERSION:STRING=2.0 -DOCL_OFFLINE_BUILD_HAWAII_KERNEL:BOOL=ON -DCMAKE_INSTALL_PATH:PATH=/opt/clBLAS2.1 CMakeLists.txt

If some dependencies are not installed properly, you will get some errors in the cmake output such as libacml.so not found. add the acml install path "export ACML_ROOT=/opt/acml5.3.1" into the ~/.bashrc file

2.sudo make 

3.sudo make install 