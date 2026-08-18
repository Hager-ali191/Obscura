# Obscura
Obscura is an invisibility cloak effect , It detects a specific color in each video frame and replaces those pixels with a background image captured earlier. It looks like the cloth region shows whatever was behind you creating the illusion that you're invisible.


## important links or information or explanation about the project will be below :

- It is the same principle used in green-screen (chroma key) compositing in movies and weather broadcasts.
    - **chroma key** :  is a visual-effects and post-production technique for compositing (layering) two or more images or video streams together based on color hues (chroma range).
    - **chroma keying** can be done with backgrounds of any colour that are uniform and distinct, but green and blue backgrounds are more commonly used because they differ most distinctly in hue from any human skin colour.

## **Key Concepts :**

- Color space conversion (BGR → HSV)
- Color thresholding / masking
- Bitwise operations (AND, OR, NOT) to combine images based on a mask
- Morphological transformations for noise cleanup
- Real-time video frame processing with a webcam



## Testing with a Static Image (Instead of Live Video)

- The logic doesn't really change — you're just working with two images instead of a live stream:

- Image A: The "cloak" photo — a picture of you (or an object) wearing/holding something in your chosen magic color (say, red or green cloth).
- Image B: The background photo — a picture of the same scene, same camera angle, but without you/the object in it.

- The critical requirement: both images must be taken from the exact same camera position, ideally with the camera on a tripod or stable surface, so the backgrounds line up pixel-for-pixel.
- If the camera moves even slightly between shots, the "reveal" will look distorted or misaligned.

- Then the same masking process from before applies:
    - Convert Image A to HSV.
    - Threshold to detect your chosen color → creates a mask.
    - Clean the mask (remove noise/holes).
    - Wherever the mask says "this is the cloak color" → pull those pixels from Image B (the background).
    - Wherever the mask says "this is NOT the cloak color" → keep the original pixels from Image A.
    - Merge both parts into one final image.

- The output: a single still image where the "cloaked" object/person has vanished and been replaced by the background.

- This is actually a great way to test and tune your color thresholds before trying it live — because with a single static image, you can experiment with the HSV ranges repeatedly without worrying about lighting flicker or motion, and see instantly whether your mask is picking up the right pixels.




## The Concept: "Painting Invisibility"
- Capture a clean background (same as before) — a frame of the scene with nothing there, or nothing you want to hide.
- Set up mouse event tracking — OpenCV lets you listen for mouse actions (movement, clicks, dragging) on the video window. This is how "drawing" tools work in general — Paint, Photoshop, etc. all use this same idea: track cursor position and respond to it.
- Build a mask progressively, based on mouse movement:
    - Start with a blank (all-black) mask — meaning "nothing is erased yet."
    - As you click and drag your mouse over the video window (like using a paintbrush), the tool marks those coordinates as "white" in the mask — meaning "this area should be replaced with the background."
    - This mask accumulates over time — the more you "paint," the more of the mask becomes white.
- Apply the same blending as before, every frame:
    - Wherever the mask is white (your painted/brushed areas) → use pixels from the background image.
    - Wherever the mask is black (untouched areas) → use pixels from the current live frame.
    - Merge both together and display.
- Because this happens continuously (frame by frame), as you keep moving your mouse/brush over your face or any object, more and more of it "disappears" — revealing the background behind it, live, like magic erasing.

### Key New Concepts
- Mouse callback functions — how to detect mouse position, clicks, and drag motion on an OpenCV window.
Persistent/accumulating masks — unlike the cloak version where the mask is recalculated fresh every frame, here the mask needs to remember what's already been painted, so erased areas stay erased as you keep moving.
- Brush size/radius — instead of marking just a single pixel where your mouse is, you'd typically mark a small circular area around the cursor (a "brush radius") so it behaves like a real paintbrush, not a single-pixel dot.
- Optional: Undo/reset — since you're manually painting, you may want a key press (like pressing 'r') to reset the mask and bring everything back to "visible" again.

## **kaustubh sadekar** project repo : https://github.com/kaustubh-sadekar/Invisibility_Cloak.git
