Here the mappings from Blender to XML3D:

| Blender                   | XML3D                                | Resource          |
|---------------------------|--------------------------------------|-------------------|
| Object                    | &lt;group&gt;                        | index.html        |
| Mesh, Curve, Surface ...  | &lt;model&gt; (instance)             | index.html        |
|  Mesh, Curve, Surface ... | &lt;asset&gt; (data)                 | assets/*name*.xml |
| Lamp                      | &lt;light&gt; + &lt;lightshader&gt;  | index.html        |
| Camera                    | &lt;view&gt;                         | index.html        |
| Material                  | &lt;shader&gt;                       | material.xml      |
| Armature                  | &lt;data&gt; (bone hierarchy)        | armature.xml      |