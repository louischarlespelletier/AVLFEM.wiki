# AVL_PREP_init
The following documentation describes the preprocessor capacity and how to used them.

## Supported curves
Bellow you will find a list of the curves that can be used to create a face loop.

### Line
> ![Line definition](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/014-AVL_PREP_init_package/CRV_Line.png)

> Geometry dict call
>```python
> 'Segment_id': {
>                Type: 'line',
>                'p0': [float, float],
>                'p1': [float, float]
>                }
>```

### Polyline
> ![Polyline definition](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/014-AVL_PREP_init_package/CRV_Polyline.png)

> Geometry dict call
>```python
> 'Segment_id': {
>                Type: 'polyline', 
>                'p': [[float, float],
>                      [float, float],
>                      ...,
>                      [float, float]]
>                }
>```

### Arc
> ![Arc definition](https://github.com/louischarlespelletier/AVLFEM/wiki/Attachments/014-AVL_PREP_init_package/CRV_Arc.png)

> Geometry dict call
>```python
> 'Segment_id': {
>                'Type': 'arc',
>                'p0': [float, float],
>                'center': [float, float],
>                'p1': [float, float]
>                }
>```
