# SbgatCore

The following proposes a breakdown of the functionalities of SbgatCore

## SBGATRefFrame
`SBGATRefFrame` is used to represent a reference frame : the conjunction of an origin and a set of three orthogonal vectors defining the orientation of this frame with respect to another. This class is not used on its own, but is wrapped within an instance of `SBGATFrameGraph`. 

In SBGAT, frames are simply identified by their names (ex: "N" , "B", "my_frame"). 
## SBGATFrameGraph

`SBGATFrameGraph` is used to construct a frame conversion graph. Let us imagine that a given problem features the following frames:
- `N` : the inertial frame of reference
- `B`:  a body-fixed frame attached to some small-body center-of-mass
- `L`: a frame associated to some local feature on the small body
- `S` : a spacecraft frame

A typical frame graph would then look something like

```
            N
          /   \ 
         S     B
                \
                 L

```

We can create this graph through
```
        // Creating the frame graph
        SBGATFrameGraph frame_graph;
        

        // Adding frames to the graph
	frame_graph.add_frame("N");
	frame_graph.add_frame("B");
        frame_graph.add_frame("L");
        frame_graph.add_frame("S");

        // Adding edges to the graph
	frame_graph.add_transform("N","B");
        frame_graph.add_transform("N","S");
        frame_graph.add_transform("B","L");
```

Notice the order of the arguments in the `add_transform` method. The first argument refers to the *parent* frame, while the second one denotes the *child* frame. By default, all frame transforms have their origin and their attitude MRP set to `(0,0,0)`. 

Specifying non-trivial frame transforms can be done like so (for the specific case of the `B`,`N` transform)

```
arma::vec::fixed<3> mrp = {0.1,0.2,0.3};
arma::vec::fixed<3> origin = {-0.1,0.2,-0.3};

frame_graph.set_transform_mrp("N","B",mrp);
frame_graph.set_transform_origin("N","B",origin);
```

At this stage, the origin of the `B` frame expressed in the `N` frame is thus `origin`, and the attitude of the `B` frame with respect to the `N` frame is represented by `mrp`. Specifically, `mrp` instantiates the direction cosine matrix `[BN]` as defined by Schaub and Junkins. The frame graph can then be used to convert vectors from one frame to the other. 

Here is the conversion of a vector expressed in the `S` frame, `r_in_S`, into the `L` frame: 

```
arma::vec::fixed<3> r_in_L = frame_graph.convert(r_in_S,"S","L");
```


This conversion will not conserve the vector's magnitude. However, if the converted vector is a unit vector (aka a direction), then the norm will be conserved if only the rotational component of the conversion is applied. This can be achieved by setting the last argument of `convert`, `conserve_norm`, to `false`. In so many words,

```
arma::vec::fixed<3> u_in_L = frame_graph.convert(u_in_S,"S","L",true);
```
The last argument of `convert` is set to `false` by default.



## SBGATPolyhedronGravityModel
## SBGATMassProperties
## SBGATSrpYorp
## SBGATSphericalHarmo
## SBGATObjWriter
## SBGATObs
## SBGATObsRadar
## SBGATObsLightcurve
## SBGATTrajectory



# SbgatGui