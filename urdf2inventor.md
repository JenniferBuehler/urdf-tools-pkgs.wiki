The [urdf2inventor][urdf2inventor] package provides a library and some executables to convert from URDF to inventor.

The URDF files to convert has to be URDF, **not xacro**!!

To convert from xacro:

``rosrun xacro xacro --inorder <your-xacro-file>.xacro > <your-urdf-output-file>.urdf``

To convert a URDF file:

``roslaunch urdf2inventor urdf2inventor.launch urdf_file:=<your-file> output_dir:=<your-output-directory>``

[urdf2inventor]: https://github.com/JenniferBuehler/urdf-tools-pkgs/tree/master/urdf2inventor 
