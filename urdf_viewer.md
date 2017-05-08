The [urdf_viewer][urdf_viewer] package provides a simple viewer to display a URDF file (using SoQt). It is based on the [urdf2inventor][urdf2inventor] package.

The URDF files to convert has to be URDF, **not xacro**!!

To convert from xacro:

``rosrun xacro xacro --inorder <your-xacro-file>.xacro > <your-urdf-output-file>.urdf``


To display a URDF file:

``rosrun urdf_viewer urdf_viewer_node <your-urdf-file> [<link name to start from>]``

Or, you can view the inventor files directly:

``rosrun urdf_viewer urdf_viewer_node <inventor-file-to-view> --iv``

### Common mesh rotation issue

If your robot does not look right, you may have to rotate the URDF visuals.
Please see [this wiki page][mesh_rotation] for more details.

[urdf2inventor]: https://github.com/JenniferBuehler/urdf-tools-pkgs/wiki/urdf2inventor 
[urdf_viewer]: https://github.com/JenniferBuehler/urdf-tools-pkgs/tree/master/urdf_viewer 
[mesh_rotation]: https://github.com/JenniferBuehler/urdf-tools-pkgs/wiki/mesh_rotation
