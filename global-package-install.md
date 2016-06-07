#How globally installed packages are handled

Using ```lms-install-dependency <packagename> --global --make``` the package will be downloaded in ```~/.lms/lms_dm/dependencies```
Afterwards it will be build in ```~/.lms/lms_dm/build```. 
 * libs will be copied to ```~/.lms/lms_dm/lib```
 * executables will be copied to ```~/.lms/lms_dm/bin```
 * headers will be copied to ```~/.lms/lms_dm/include```
