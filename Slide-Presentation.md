
<img src="https://github.com/user-attachments/assets/6641285f-08b4-49b5-b773-09e7558a0c6d" alt="Slide Presentation and Control Panel" width="600">

# About the prefab
The SlidePresentation prefab allows a slideshow presentation to be displayed in a scene. It works in tandem with the Slide prefab, which is the slide itself. It iterates through a set of instances of the Slide prefab and displays their contents. The SlidePresentation.cs script has many public methods which can be used to control the slideshow. It also invokes events when performing certain actions, which other scripts can listen to.

It has the following features:
- Display any image.
- Iterate backwards or forwards through its slides.
- Iterate forwards automatically in a chosen interval using its "Automatic Slideshow" functionality.
- Can be turned on or off.
- Play video clips and corresponding audio.
- Adjust video clip audio volume.
- Mute video clip audio volume.

# Adding prefabs to the scene
- Download and install the latest Unity Package from [Releases.](https://github.com/vr4vet/vr4vet/releases)
- Drag the SlidePresentation prefab to your scene from Assets/VR4VET/Components/SlidePresentation/Prefabs/SlidePresentation.prefab
- Adjust its position and scale. I do not recommend changing its width and height attributes, although it is not prohibited and may be required when a different aspect ratio is needed.
- Drag as many Slide prefabs as required to your scene from Assets/VR4VET/Components/SlidePresentation/Prefabs/Slide.prefab. Do one for each of the presentation's slides. They can be placed anywhere in the hierarchy, but making them children of the SlidePresentation might be the easiest.
- (Optional) Drag the SlideController prefab to your scene from Assets/VR4VET/Components/SlidePresentation/Prefabs/SlideController.prefab and position and scale as desired.

You will then end up with a hierarchy that looks something like this:  

<img src="https://github.com/user-attachments/assets/c615aa51-bf1e-4ed5-a85f-158746f15791" alt="Hierarchy" width="500">  



# Setting up the SlidePresentation prefab
- Make sure the "Powered On" check mark is checked unless the intention is to power it on at runtime.
- Enable "Automatic Slideshow" if the presentation is supposed to change to the next slide at a set interval. For manual operation, leave this unchecked.
- Configure "Automatic Slideshow Interval" to set how many seconds the interval should last if "Automatic Slideshow" is enabled or if it will be at runtime.
- Check "Mute Audio" if video clips should be silent.
- Place all instances of the Slide prefab in the scene in the "Slides" list. SlidePresentation.cs will iterate through these.
- (Optional) Place an UI Image component that has Image Type set to "Filled", Fill Method to either "Vertical" or "Horizontal", and Fill Origin to "Bottom" if Fill Method is "Vertical" or "Left" if "Horizontal" in the "Volume Bar" slot. This will automatically be filled when audio volume is adjusted (See the Reception scene for an example).

An example of how SlidePresentation can be set up:

<img src="https://github.com/user-attachments/assets/fa42cd54-0970-43f7-85e1-174a8561faf8" alt="Slide Presentation Inspector" width="600">


# Setting up the Slide prefabs
- Place an image file that has Texture Type "Sprite (2D and UI)" in the "Slide Texture" slot. This is the slide itself.
- (Optional) Place a video clip in the "Video Clip" slot.
- (Optional) Adjust the video clip's position using the "Video Clip Position" attributes.
- (Optional) Adjust the video clip's scale using the "Video Clip Scale" attribute.

An example of how a Slide can be set up:  

<img src="https://github.com/user-attachments/assets/6ff8bcf5-e910-4b31-854f-64a221436f03" alt="Slide Inspector" width="600">



# Setting up the SlideController prefab
- Go through all buttons' OnClick() events and connect the corresponding public methods in SlidePresentation.cs. 
- Place the "Bar" object (found in "VolumeBar" in the Audio Panel) in SlidePresentation's "Volume Bar" slot. 
- Make sure that UI elements match SlidePresentation's starting state. This especially applies to toggleable UI elements as they may be in the wrong visual state when configured incorrectly!
- See the Reception scene for an example.


