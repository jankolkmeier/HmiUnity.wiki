# HmiUnity
This repository contains extensions to the Articulated Social Agents Platform to integration to Unity. That means controlling animation of face, lips and body motion of virtual characters in Unity from an instance of ASAP, i.e. a "Unity Embodiment". Technically, this just means sending specification of the to-be-animated character from Unity to ASAP, and then sending the animation (bone rotations, morph values) frame-by-frame to Unity. The protocol for this is documented [here](https://github.com/jankolkmeier/HmiUnity/wiki/Protocol).

## What's what & Dev Setup
The integration of Unity and AsapRealizer is managed on Github (see [here](https://github.com/jankolkmeier/HmiUnity) ). The integration involved some changes to the [ASAP project](https://github.com/ArticulatedSocialAgentsPlatform) itself. These have been forked (see list below). To get everything working from source, we currently need to clone the following repositories into one folder:

  - [[https://github.com/jankolkmeier/HmiUnity  |  https://github.com/jankolkmeier/HmiUnity]]
    - After cloning, inside the HmiUnity folder, do 'git submodule update --init --recursive' to fetch the right version of UnityAsapIntegration
  - [[https://github.com/jankolkmeier/HmiCore  | https://github.com/jankolkmeier/HmiCore]]
  - [[https://github.com/jankolkmeier/AsapRealizer | https://github.com/jankolkmeier/AsapRealizer]]
  - [[https://github.com/ArticulatedSocialAgentsPlatform/hmibuild | https://github.com/ArticulatedSocialAgentsPlatform/hmibuild]]
  - [[https://github.com/ArticulatedSocialAgentsPlatform/AsapEnvironment | https://github.com/ArticulatedSocialAgentsPlatform/AsapEnvironment]]
  - [[https://github.com/ArticulatedSocialAgentsPlatform/AsapResource | https://github.com/ArticulatedSocialAgentsPlatform/AsapResource]]
 
Also put a copy of **HmiResource** in the same folder (ask Dennis if you don't have one).
Other requirements (this should be everything even if installing on a blank machine): 

 - python 2.7
 - eclipse (neon works, install Lombok!)
 - java jdk 1.8 (don't forget to set JAVA_HOME env var)
 - apache apollo (create & run a broker with default settings)
 - apache ant (add to path)
 - Unity3d (Latest)
 - git

## To run the example:
 1. Do an `ant resolvelist` in the following folders:
    - AsapRealizer
    - AsapEnvironment
    - HmiCore
    - HmiUnity/HmiUnityEmbodiments
 2. go to HmiUnity/HmiUnityEmbodiments
 3. Do `ant compilelist`
 4. Do `ant main` and select "hmi.unitydemo.UnityEmbodimentDemo"
 5. Do `ant run -Dlogback.configurationFile=logconfig.xml -Drun.argline="uma/agentspec.xml"`
    - the `-Drun.argline=""` value is the path to the agentspec you want to use.
 6. Open the Unity project (HmiUnity/Unity/BlankAsapUnity) with Unity3D & import UMA2 from assetstore.
 7. Open Unity example scene (Assets/UnityAsapIntegration/ExampleScenes/).
 8. Select ASAP in the Hierarchy; the Inspector shows an ASAP Manager script which calls for the IP address of the Apollo broker.
 9. Play.

## To get a dev setup in Eclipse:
 1. Follow step 1 above (if not already done)
 2. Then do an `ant eclipsesourceprojectlist` in the same folders
 3. Import all projects recursively with eclipse (File -> Import -> General -> Existing Projects into Workspace)
 4. Fix any other eclipse errors (I had an odd one with RsbWorldEnvironment, removing the whole project was fine)
 5. Open hmi.unitydemo.UnityEmbodimentDemo in the HmiUnityEmbodiment project. In run configuration, make sure you have: `-Djava.library.path="lib" -Dlogback.configurationFile="logconfig.xml"`. You can put the path to the agentspec that you want to load in the argline.
 6. Follow steps 6 & 7 above for the unity application.

##  What's working?
Most BML messages that control Pose (gaze at, point at, etc.) and animations (beats, etc.) should just work, including all procedural/keyframe animations & poses that were previously available to Armandia, etc. Since a proper retargeting approach has been implemented following the method of [[ http://link.springer.com/chapter/10.1007/978-3-642-34710-8_13 | Feng et. al. (2012) ]], this works with any humanoid-ish armature imported in Unity.

Those agents that unity is able to configure for their Mecanim animation system work best, as the matching of bone-names between HAnim and a target skeleton is done using unity's internal method - but manual overrides are possible.

For the UMA characters, facial expressions and individual action unit controls are supported through the FACS2Morph and AU2Morph converters (see HmiUnity/HmiUnityEmbodiments/resource/uma/face/facebinding.xml). On the unity end, this is realized by exposing the ExpressionPlayer controls as morph targets to ASAP. Morph-based lip-syncing is similarly supported if morphs for the IKP viseme set are exposed and mapped in HmiUnity/HmiUnityEmbodiments/resource/uma/face/visemebinding_ikp.xml.

Unity can also keep ASAP updated about locations of GameObjects when they have the WorldObject behavior component attached. I.e. using those objects' names in BML as targets for gaze or pointing is possible.

## Towards full integration of Unity

  - In the retargeting procedure, the alignment of bones of the target skeleton to the canonical HAnim skeleton still needs some improvements. Maybe there is a better canonical skeleton to be used than the one of Armandia (which doesn't even include all HAnim bones...).
  - An exporter/importer for keyframe animations and poses, such as from Motive MoCaps or possibly unity animations is needed. There are various possible approaches to this, but I would advise on some exporter written in Unity, following the general philosophy of preferably solving such problems in Unity as they can be more easily debugged visually. Note that we can follow Feng et.al.'s advice on how to deal with keyframe animations that use a non-canonical skeleton.
  - A visual editor in Unity to specify mixedsystems (replacing PhEditor) would be helpful. Or even better, procedural generation of the specs (at least for UMA avatars, which provide some meta information about their skeletons that should make this a bit less painful). This is important as currently, the armandia/blueguy mixedsystems don't work well at all with other skeletons.
  - As mentioned above, for facial expressions, we currently have only implemented the IFaceTarget interface for UMA's PoseBone-based ExpressionPlayer controls.  For other, non-UMA/ExpressionPlayer facial rigs, we still need to implement the IFaceTarget interface - i.e. for BlendShapes and various bone-based rigs (that may use animation clips or scripted displacements). Then, a generic editor to synthesize new facial expressions in unity from a smaller set of primitive face targets would be nice. This is currently demonstrated in the ExpressionTargetEditor(Inspector).cs, but for UMA's ExperssionPlayer face targets only.
  - A visual editor to help making spline-based procedural animations?
  - Moving from the Binary Protocol to a more human-readable one? (In general, serialization of objects needs improvement).
  - Locomotion component for (small) spatial adjustments (important for VR/proxemics research)
  - Allowing specification of unity-driven animation coroutines & controls that can be triggered from BML? I.e. let the unity animation engine take over to play an animation.


