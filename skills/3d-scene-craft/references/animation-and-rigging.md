# Animation and rigging

This reference covers motion in demo scenes: easing and timing, bind poses, attachment sockets and additive clips. It assumes the engine plays glTF animations or animates node properties directly.

## Easing and timing

Real objects speed up and slow down. Linear motion that starts and stops at full speed looks mechanical and is hard to follow.

- Ease state changes in and out, such as a smooth step or a cubic ease. Ease out alone suits things that arrive, such as a panel or a label. Ease in alone suits things that leave or fall.
- Give each move a duration the eye can follow. Small changes, such as a color or a pulse, take about 0.2 to 0.4 seconds. Moves across the scene take about 0.6 to 1.5 seconds. Large camera moves take 1.5 to 3 seconds.
- Hold each important state for at least 0.5 to 1 second before the next change, so it can be read and captured.
- Add a pause of about 1 second before a loop restarts, so the viewer sees where it begins.
- Use a small anticipation before a big move, such as a crane hook dipping before it rises, and a small settle after it, such as the hook swinging and coming to rest. Keep both short and small, so they explain weight without stealing time.
- Keep physical motion physical. A body that falls accelerates under gravity, and a pendulum swings with its own period, so drive those from the simulation, not from a hand-drawn curve.

Change one thing at a time when the idea is the change. When two things move at once, the viewer does not know which one to watch.

## Bind poses

The bind pose is the pose a mesh was skinned in. In glTF, each joint's inverse bind matrix brings the mesh into that joint's space, and only the joint transforms move the skinned mesh: the transform of the skinned mesh node itself is ignored.

- Model the mesh in its bind pose, usually a T-pose or an A-pose, with arms away from the body so skin weights do not bleed between the arms and the torso.
- Keep scale at 1 and rotation at 0 on the armature and the mesh before skinning. Applied transforms keep the bind matrices clean.
- Check the bind pose in the engine before any clip plays. A mesh that looks twisted or exploded in its bind pose has wrong bind matrices, wrong joint order or a transform on a parent that the export did not expect.
- Limit weights to four joints per vertex when the engine reads four, and normalize them so they add up to 1.

## Attachment sockets

A socket is a named node under a joint that marks where an item attaches and which way it faces, such as `socket_hand_right` under the right hand joint.

- Attach items to the socket, not to the joint. The socket carries the offset and the rotation, so the item's own mesh stays in its natural orientation.
- Agree on the item's axes once for the project, such as the handle along +Y and the blade toward +Z, and turn every socket to match them. glTF's own convention is +Y up and +Z as the front of an asset.
- Look up the joint by name, never by index. Joint order changes when the rig changes.
- Check the attachment in the bind pose and in the most extreme pose of each clip. An item that is right in the bind pose and upside down in a clip usually sits on the wrong joint or uses the joint's axes instead of the socket's.
- When an item flips at the start of the clip, check the handedness and the up axis of the conversion between the modeling tool and the engine before you rotate anything.

An item upside down at the wrong bone is two defects, and each has its own fix: the lookup must name the right joint, and the socket's rotation must match the item's axes. Rotating the item mesh to hide one of them breaks the next item that uses the same socket.

## Additive clips over a base pose

An additive clip stores the difference from a reference pose, such as a wave of the arm, and adds it on top of whatever plays underneath, such as a walk.

- Choose the reference pose on purpose, usually the first frame of the additive clip or the rest pose, and make the engine compute the difference against that same pose.
- Author the additive clip on the same skeleton as the base. Bones that the clip does not touch must carry no key, or their reference values cancel the base motion.
- Blend the additive layer in and out with a weight over about 0.2 to 0.3 seconds, never by switching it on in one frame.
- Show the base alone, the additive clip alone on the reference pose, and the two together, side by side or in sequence with labels, when the scene demonstrates additive animation.
- Check for drift. An additive rotation that does not return to zero at the end of its clip leaves the bone bent after the clip ends.

## Morph targets in motion

Morph targets blend between stored shapes with weights from 0 to 1.

- Animate weights with easing, like any other motion. A smile that snaps on looks like a glitch.
- Combine targets with care. A smile and an open mouth at full weight together can push vertices through each other. Test each pair that the scene combines.
- Keep the normals of each target, or the shading of the neutral face stays on the changed shape.

## Animation checklist

- [ ] Moves ease, durations suit their size, and every important state holds long enough to read.
- [ ] Loops pause before they restart.
- [ ] The bind pose looks right in the engine before any clip plays.
- [ ] Items attach to named sockets, and they are right in the bind pose and in the extreme pose of each clip.
- [ ] Additive clips use a stated reference pose, blend in and out and return to zero.
- [ ] Morph targets ease, keep their normals and combine without crossing faces.
