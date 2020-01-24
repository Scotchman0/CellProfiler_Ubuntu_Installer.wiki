What do I do if my CellProfiler installation isn't working properly or won't install?

You've come to the right place! Generally, the answer is: make sure your system is full up to date and then re-run the install baseline. Check for your issue in my Issues page, (I document common errors and solutions there even though it's just a conversation with myself - maybe you'll find my workaround).

Feel free to submit a bug report if I haven't touched on it elsewhere.


######################

Common error:   File "h5py/h5f.pyx", line 88, in h5py.h5f.open
OSError: Unable to open file (file signature not found) When running ClassifyPixels-Unet

Resolution: Quit program, navigate to: ~/CellProfiler/cellprofiler/.cache/ and delete (or move) unet-checkpoint.hd5
Then re-run your project and it will download a fresh weights file for classifying. 