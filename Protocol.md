# Messages
Here some messages, roughly in order of how the communication goes. Note that this does not yet represent the current protocol (which still uses an undocumented version of the binary messages suggested at the end).

-------------------------------

**AgentSpecRequest** (Asap => Unity)
```javascript
{
    "msgType": "AgentSpecRequest",
    "agentId": "SomeAgentID",
    "source": "scene"
}
```
* On startup, Asap will send this message to Unity, expecting back an ```AgentSpec``` message for agent ```agentId```.
* The ```source``` property could be used to specify a prefab location instead, so that different agents could be instantiated from the asset resources without restarting the application?

-------------------------------

**AgentSpec** (Unity => Asap)
```javascript
{
    "msgType": "AgentSpec",
    "agentId": "SomeAgentId",
    "nBones": 99,
    "nFaceTargets": 24,
    "bones": [
        { 
            "boneId": "boneID",
            "parentId": "parentBoneID",
            "hAnimName": "hAnimName",
            "transform": [ 0, 0, 0, 0, 0, 0, 1 ]
        },
        // ...
    ],
    "faceTargets": [
        "SomeFaceTarget",
        "SomeViseme_Disney_1",
        "SomeViseme_Disney_2",
        // ...
    ]
}
```
* A specification of the Unity agent for Asap that mainly contains the skeleton in hAnim rest pose as well as a list of named faceTargets.
* ```agentId``` should match the ```agentId``` requested in the ```AgentSpecRequest```.
* In the list of bones, ```boneId``` and ```hAnimName``` should be unique.
* The root bone is the first bone in the list and has an empty string set for ```parentID```.
* The ```transform``` array contains 7 number, first 3 are position x,y,z, last 4 are rotation qx,qy,qz,qw
* The order of the bones and face targets matters, as Asap will respond with arrays joint positions/rotations in the same order.
* The bone position/rotation is the local position, except for the root bone, which is global. Due to how the retargeting is solved in Unity currently, the rotation aspect of the bone's transform will always be the Quaternion.identity. 
* There is no min/max/default value for faceTargets. Asap assumes 0-1, 0 being default. Any other mapping of these values is left to the Unity implementation of faceTargets.
* One major addition to the ```AgentSpec``` would be physics related (i.e. colliders, mass, rotation joints, etc.). But that's a long way down the road.

-------------------------------

**AgentState** (Asap => Unity, *possibly Unity => Asap for FB during Unity-driven animation?*)
```javascript
{
    "msgType": "AgentState",
    "agentId": "SomeAgentID",
    "nBones": 99,
    "nFaceTargets": 24,
    "boneValues": [
        { "t": [ 0, 0, 0, 0, 0, 0, 1 ] },
        { "t": [ 0, 1, 3, 0, 0, 0, 1 ] },
        // ...
    ],
    "faceTargetValues": [
        0.1,0,1.0, // ...
    ]
}
```
* Describes the pose/faceTargets that the agent should assume. There is location/rotation for each bone and a value for each faceTarget.
* Again, here the **order** of the values in the ```bones``` and ```faceTargets``` is the same as in specified in the original ```AgentSpec```.
* The arrays under ```bones``` are the 7 position/rotation values just like in the ```transform``` properties in ```AgentSpec```.
* We could save some space by removing the 3 position values from all bones that only need a local rotation (basically all except the root bone).
* This same message could be used to send the agent's state to Asap if need be.

-------------------------------

**WorldObjectUpdate** (Unity => Asap)
```javascript
{
    "msgType": "WorldObjectUpdate",
    "nObjects": 4,
    "objects": [
        { 
            "objectId": "SomeWorldObjectName",
            "transform": [ 0, 0, 0, 0, 0, 0, 1 ],
        },
        // ...
    ]
}
```
* Sends an update of world objects in the scene that should be able to Asap/Dialog Manager.
* In principle, we only need to send objects that changed. However, they need to be seen at least once to let Asap know that they exist. I guess easiest is to include all of them in ```objects``` once every second, and only those that moved in messages that are sent every frame.
* ```objectId``` should be unique.
* The ```transform``` array contains 7 number, first 3 are position x,y,z last 4 are rotation qx,qy,qz,qw

-------------------------------

# Binary Messages in ```AgentState```
If it turns out that the overhead of writing data in cleartext is makes messages to large to send or to expensive to parse, we might consider sending the arrays of bone position/rotation values and face targets as base64 encoded binary strings. I suggest to denote this by using ```binaryBoneValues``` and ```binaryFaceTargetValues``` fields instead of ```boneValues``` and ```faceTargetValues```.

**AgentState** (Binary version)
```javascript
{
    "msgType": "AgentState",
    "agentId": "SomeAgentID",
    "nBones": 99,
    "nFaceTargets": 24,
    "binaryBoneValues":  "[base64 encoded sequence of float bytes]",
    "binaryFaceTargetValues": "[base64 encoded sequence of float bytes]"
}
```
* Floats (single precision numbers) typically use up 4 bytes.
* Every 7*4 bytes then contain the translation/rotation values of a bone in the ```bonesBinary``` blob (again, using the same order for the bones as in the original ```AgentSpec```).
* Every 4 bytes in the ```faceTargetsBinary``` blob then describe the value for a named faceTarget (again, order...).
* We do need to take care of the endianness between Java end C#/.NET!
* The same could be done for the ```WorldObjectUpdate``` messages, but since there are typically only a few objects (that might not even need to be updated every frame), the payoff is probably much smaller.