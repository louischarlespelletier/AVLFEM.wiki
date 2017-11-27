# Handbook: AVL Python Geometry
This handbook entry is aimed at explaining the structure used to create a geometry in python via an geometric python
dict. This is the optimised method of geometry handling in AVL_FEM it is therefore strongly recommended.

Refer to the [geometry handling](https://github.com/louischarlespelletier/AVLFEM/wiki/004-Handbooks##Geometry_Handling)
section for other means of entering geometries in AVL.

## The geometry dictionary
The geometry is defined by assembling a face dictionary with a segment dictionary into the geometry dictionary. A 
minimal example looks like the following.

> EXO: General Geometry Dict tree
>```python
>Geometry =  {
>    '__FACES__':{
>        'face01': {
>            '__SEGMENTS__':{
>                's1': {segment_parameter},
>                's2': {segment_parameter}
>                }
>            },
>        'face02': {
>            '__SEGMENTS__':{
>                'foo': {segment_parameter},
>                'bar': {segment_parameter}
>                }
>            }
>        }
>    }
>```
> Note that any key surrounded by `__` is a protected term.

## The `__Faces__` key
This is the first block in the dict. It is used to create the list of faces that are going to be meshed later. In the example above,
the faces to mesh are identified by a key ('face01' and 'face02'). The name given to each face can be any string.\
The Geometry variable can only contain one `__FACES__` key. All others will be ignored.\


## The `__SEGMENTS__` key
`__Faces__` is a dictionary containing multiples segments that form a closed loop. Therefore the elements defining each face will be
a list of segments. AVL looks for this list under a `__SEGMENTS__` dictionary.\
Each face can only contain one `__SEGMENTS__` dict.

### Elements of the `__SEGMENTS__` key.
The list of segments is defied by an id string followed by the curve definition.\
A line segment would look as follows:
> EXO: line segment
>```python
>'s1': {'Type': 'line', 'p0': [0.0, 0.0],  'p1': [0.25, 0.0]}
>```
A list of supported segments and their definition can be found in the [AVL_PREP_init](https://github.com/louischarlespelletier/AVLFEM/wiki/014-AVL_PREP_init_package##Supported_curves)
package documentation
