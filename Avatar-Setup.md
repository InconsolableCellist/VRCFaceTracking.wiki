# Example Avatar Setup
> ***Credits to [InconsolableCellist](https://github.com/InconsolableCellist) for the work on these docs!***

1. [Eye Tracking](#eye-tracking)
2. [Lip Tracking](#lip-tracking)

# Eye Tracking 

## Parameters

VRCFaceTracking provides up to 15 parameters you can add to fully control eye tracking. However, you have limited space in your VRCExpressionParameters object and will need to pick and choose.

The full list is here: [README.md](https://github.com/benaclejames/VRCEyeTracking/blob/master/README.md)

* Add the parameters you want to your VRCExpressionParameters object as described in that README. To save space you can also use one eye parameter to control both in some cases, like `LeftEyeLid` to control blinking or `LeftEyeWiden` to control widening for both eyes.

* In your FX Object, add those same parameters to the `Parameters` tab

## Layers

In the Layers tab in your FX Object, add animation layers corresponding to all the eye controls you want to add. For example, add the following layers: 

* Left Eye Movement

* Right Eye Movement

* Left Eye Blink

* Right Eye Blink

* Pupil Dilation

* Eyes Widen

As mentioned above, you can also control both eyes together, which this guide will show you how to do for blinking.

Set the layers' weight to `1`

## Blinking

This guide will setup blinking on both eyes by controlling it with just the left one. You can instead repeat the below commands for just left/right eyes to do independent blinking, or use it as the basis of dynamically linking/unlinking the eyes using a gesture or control.

1. Create two new animations: `anim_blink` and `anim_unblink`. These animations should control the blendshape(s) or the bones to fully blink/unblink your avatar's eyes

2. Create a new Blend Tree as the default state in the blinking layer. It should be the only state and Entry should automatically transition to it 

3. Double click the blend tree to open it and make it a "1D" Blend Type. Set the Parameter to "LeftEyeLid" 

4. Add two motions: `anim_blink` and `anim_unblink`. The former should have a threshold closer to 0 and the latter to 1

5. You can keep the threshold values at `0` and `1`, or you can experiment to find out what works best for your eyes. These values control at what point the animations begin to blend into one another, and you'll likely want some deadzone so your eyes aren't fluttering. I set it mine to `0.4` and `0.9`.
> **TIP** You can view the current values returned by the mod by opening the Debug menu in VRChat and viewing the parameters live.
## Eye Movement
1. Create animation files for each eye or for both eyes. I created:
* `anim_left_eye_left`
* `anim_left_eye_right`
* `anim_left_eye_up`
* `anim_left_eye_down`
* `anim_left_eye_default`

and

* `anim_right_eye_left`
* `anim_right_eye_right`
* `anim_right_eye_up`
* `anim_right_eye_down`
* `anim_right_eye_default`

`anim_[left|right]_eye_default` should have the eye in the neutral position

2. Create a new Blend Tree as the default state in the eye motion layer. Double click it to open it and make it a "2D Freeform Directional" blend tree. Set the parameters to LeftEyeX and LeftEyeY (or RightEyeX/Y)

3. Add the five animations with the following magnitudes: 

|Motion|Pos X|Pos Y|
|---|---|---|
|anim_left_eye_left|-1|0|
|anim_left_eye_right|1|0|
|anim_left_eye_up|0|1|
|anim_left_eye_down|0|-1|
|anim_left_eye_default|0|0|

The idea being to map the correct animations to the correct positions in the map (left, up, right, down, center). Unity will then blend the animations together via 2D interpolation to produce the properly deformed eye.

I also recommend playing with these values as mentioned above with blinking. I use the following values:

|Motion|Pos X|Pos Y|
|---|---|---|
|anim_left_eye_left|-0.7|0|
|anim_left_eye_right|0.7|0|
|anim_left_eye_up|0|0.7|
|anim_left_eye_down|0|-0.7|
|anim_left_eye_default|0|0|

Repeat the same thing for the right eye, or haver the `anim` clips control both eyes at the same time.

## Other Eye Controls

Pupil dilation, eyes widening, etc., are all setup similar to the above: they either use a "1D" Blend Tree or a "2D Freeform Directional" Blend Tree. In each case you'll need to first create animation clips that manipulate bones or blendshapes to produce the desired effect, then map them to parmeters in an animation layer in your FX object using a Blend Tree state.

I found good pupil dilation values to be:

|Motion|Threshold
|---|---|
|anim_eyes_pupil_constrict|0.38
|anim_eyes_pupil_dilate|0.58

But you may want to use VRChat's Debug window to view your own values.

----

# Lip Tracking

## Parameters

Just like with eye tracking, you'll want to pick parameters from the list of available parameters and add them to your VRCExpressionParameters object, then add them to your FX Object in the `Parameters` tab. The list of parameters is here: [README.md](https://github.com/benaclejames/VRCEyeTracking/blob/master/README.md)

* Add the parameters you want to your VRCExpressionParameters object as described in that README. 

* In your FX Object, add those same parameters to the Parameters tab

I recommend using the following parameters for basic control: 

|Name|Animation Purpose
|--|--
`JawOpen`|Opening/closing the mouth
`MouthUpperUpLeft`|A full smile (cheeks and eyebrows included), both sides
`MouthLowerDownLeft`|Sad mouth, cheeks and eyebrows not included (see [below](#other-lip-parameters)), both sides
`MouthPout`|Lips drawn forward and puckered/pouty
`MouthLowerInside`|Biting the lower lip 
`TongueX`|Tongue **out** and left/right, neutral in 
`TongueY`|Tongue **out** and up/down, neutral in

## Layers

Similar to eye tracking, in the layers tab of your FX Object add animation layers corresponding to all of the lip controls you want to add. For this example, add:

* Jaw Open

* Tongue 

* Smile

* Sad

* Lip Bite

* Pout

Set all the layers' weights to `1`

## Animation 

### Jaw Open

The process for each of the above parameters is very similar. We'll use Jaw Open as an example: 

1. Create two new animations: `anim_jaw_open` and `anim_jaw_closed`. Animate your character's blendshapes or bones to have the mouth be fully open or fully closed. 

2. Inside the `Jaw Open` layer, right click to add a new Blend Tree as the default state. The Entry state should automatically transition to it. 

3. Double click the new blend tree and select it. Set its blend type to `1D` and add two new motions. Drag `anim_jaw_closed` and `anim_jaw_open` to the motion. Closed should have a threshold near 0 and open a threshold near 1

4. Uncheck `automate thresholds` and choose values that work better for you, after experimentation. E.g., `0.1` and `0.6`. 

> **TIP** You can view the current values returned by the mod by opening the Debug menu in VRChat and viewing the parameters live.

### Tongue Movement

The tongue is a slightly more complicated setup, and good for seeing how to do some of the other parameters as well.

1. Create five animations:

* `anim_mouth_tongue_left`
* `anim_mouth_tongue_right`
* `anim_mouth_tongue_up`
* `anim_mouth_tongue_down`
* `anim_mouth_tongue_in`

All the animations (except `in`) should include the tongue sticking out of the mouth, but don't animate the jaw if you're going to be controlling it with a parameter (like our `Jaw Open` layer above).

2. Create a new Blend Tree as the default state in the `Tongue` layer. Double click it to open it and make it a "2D Simple Directional" blend tree. Set the parameters to `TongueX` and `TongueY`.

3. Add the five animations with the following magnitudes:

|Motion|Pos X|Pos Y|
|---|---|---|
|anim_mouth_tongue_left|-1|0|
|anim_mouth_tongue_right|1|0|
|anim_mouth_tongue_up|0|1|
|anim_mouth_tongue_down|0|-1|
|anim_mouth_tongue_in|0|0|

The idea being to map the correct animations to the correct positions in the map (left, up, right, down, in/neutral). Unity will then blend the animations together via 2D interpolation to produce the properly deformed eye.

### Other Lip Parameters

Using the above two examples you should be able to set up the other parameters, but here's something to keep in mind with your animation files:

> **Note**: Be careful you don't have two parameters driving animations that are both trying to set or reset the same blendshapes or bone movements!

Doing so may cancel out the intended animation. For example, say you have a `Smile` layer being driven by the `MouthUpperUpLeft` parameter, and you have two animation files that make your character's cheeks rise and eyebrowse raise during the smile. You then want to do the same for the `Sad` layer, and also animate the eyebrows and mouth: in this case you've created a conflict, and smiling will attempt to raise the eyebrows while the neutral animation of `Sad` is trying to lower them back down to normal.

For mutually exclusive animations like this you may be able to create a Blend Tree more like `Tongue`, with a Blend Type of 2D Simple Directional or Freeform, so that the neutral states are common for both dimensions.

