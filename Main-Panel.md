# Skin

## Header
<img width="312" height="38" alt="image" src="https://github.com/user-attachments/assets/e03e8888-ef93-4607-9f18-b911183778c2" />

will display the version of the addon you are using currently. You can also click the version number to copy debug Information to your clipboard

## Skin Selector
<img width="299" height="94" alt="image" src="https://github.com/user-attachments/assets/59b04bb9-efdb-4f79-b10b-262ba951d223" />

Picking a texture here will apply it as diffuse texture with alpha to your character. 
By default all Minecraft skins and resolutions are supported. 

Use the `Slim Arms` button to toggle between regular skins and the `Slim` Skins

## Face Configurator
<img width="301" height="479" alt="image" src="https://github.com/user-attachments/assets/5fda846f-902e-44f8-a284-c1898314111c" />

Displays the available head settings. All values here are locked from library overrides and not meant to be animated.
#todo

## Advanced Eye Settings
<img width="291" height="528" alt="image" src="https://github.com/user-attachments/assets/64c266e0-1351-465f-bf82-0420add16c97" />

Displays the available Eye Customization Settings. Most changes here need at least Material Preview Mode to be visible!

## Config Buttons
<img width="302" height="26" alt="image" src="https://github.com/user-attachments/assets/4cbdc5cd-0267-4066-9929-23e14da8aca2" />

are a debug method to copy some attributes from one character to another. This was originally meant to aid during developement. Even tho almost all attributes are supported now, it should not be used as a primary way to store and use characters.

It writes / reads almost all values from the `Skin` Category to / from a .json file

# Rig
## Eye Settings
 ### Dynamic Eyes 

<img width="292" height="97" alt="image" src="https://github.com/user-attachments/assets/2237fb4a-0db9-41bb-96a4-1f6ac067cbcf" />

Allows for easy cartoony expressions.

Default Value is 0.5

<img width="465" height="251" alt="image" src="https://github.com/user-attachments/assets/110f0086-7024-41c8-abf9-d8f21ff4d3bc" />

_Dynamic Eye = 0 (Left) vs Dynamic Eye = 1 (Right)_

### Track Eyes

<img width="222" height="152" alt="image" src="https://github.com/user-attachments/assets/44057c4f-ace9-4d9f-81e9-1021b961b49c" />

Enables Classic Eye Target Constraint

<img width="375" height="214" alt="image" src="https://github.com/user-attachments/assets/75636465-98d0-4ea5-b1e6-73b887170e85" />

The Track Parent Controls can set the Parent of the Tracker to either Root or Head

## Arm Settings
### Slim Arm
<img width="223" height="35" alt="image" src="https://github.com/user-attachments/assets/70d78b8b-de4c-497a-92d0-891483285777" />

has been moved to Skin

### IK Arms
Toggles IK vs FK for either Arm

`0 = FK `
`1 = IK`

_You can also Snap between IK and FK. Buttons for that are in the Functions Tab_

### Stretchy Arms
When IK is enabled, this will stretch the Arm to always reach its IK Handle

## Body Settings
### Torso Inherit Rotation
Toggles if the Torso inherit its rotation from the Hips

### Head Inherit Rotation
Toggles if the Head inherits its rotation from the Torso

### Hip Bone
will add an additional bone to mimic BPS V4 behaviour

## Leg Settings
### IK Legs
Toggles IK vs FK for either Leg
`0 = FK `
`1 = IK`
# Functions

### Stretchy Legs
When IK is enabled, this will stretch the Leg to always reach its IK Handle

### Fancy Feet
Attempts to keep the foot level with its handle

<img width="324" height="341" alt="image" src="https://github.com/user-attachments/assets/7ba725d4-1194-410f-b68b-1fb2cb7df8da" />

<img width="359" height="337" alt="image" src="https://github.com/user-attachments/assets/51e2df12-2ce5-48ea-a9df-666f561b508a" />


Fancy Feet On (Left) vs Fancy Feet Off (Right)

## Roundness Settings
<img width="28" height="20" alt="image" src="https://github.com/user-attachments/assets/f54c6cd2-a8d5-4f51-9ccf-27da2214a6a3" />
toggles Roundness in the Viewport

<img width="24" height="16" alt="image" src="https://github.com/user-attachments/assets/1cba24e4-0807-4fe3-b6b2-d2560daedb61" />
toggles roundness in Render

# Functions
## Helpers
keyframes all animatable Custom Properties (such as IK/FK etc) to create the needed curves in the timeline

## Snapping
uses the `Smart Snapping` from the Settings
if Smart Snapping is enabled:
Snaps in the seleted direction and automatically places keyframes 
if Smart Snapping is disabled:
Snaps in the selected direction and does not place keyframes

## Retargetting
`Regargeting` toggles if the rig is controlled by the Mixamo compatible armature or not

`Show Mixamo Rig` Unhides the mixamo rig for you to apply animations to

## Optimization
!Important! None of these Settings have an effect on the final Render

`Layer 02 Viewport` disables Layer 02 in the viewport Only

`SubD Viewport` and `Render` set the level of subdivision applied for the roundness respectively

`Proxies` toggles if proxies are displayed

`Render Mesh` toggles if the render Mesh is displayed

`Enable Geo Nodes` toggles some more expensive geo nodes in the viewport. 