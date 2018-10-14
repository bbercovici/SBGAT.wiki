# SbgatCore

The following proposes a breakdown of the functionalities of SbgatCore

## SBGATRefFrame
`SBGATRefFrame` is used to represent a reference frame : the conjunction of an origin and a set of three orthogonal vectors defining the orientation of this frame with respect to another. This class is not used on its own, but is wrapped within an instance of `SBGATFrameGraph`. 

In SBGAT, frames are simply identified by their names (ex: "N" , "B", "my_frame"). 
## SBGATFrameGraph

`SBGATFrameGraph` is used to construct a frame conversion graph. Let us imagine that a given problem features the following frames:
- "N" : the inertial frame of reference
- "B":  a body-fixed frame attached to some small-body center-of-mass
- "L": a frame associated to some local feature on the small body
- "S" : a spacecraft frame

A typical frame graph would then look something like

```
            N
          /   \ 
         S     B
                \
                 L

```

Creating such a graph requires 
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