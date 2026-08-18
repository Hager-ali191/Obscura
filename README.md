# Obscura
Obscura is an invisibility cloak effect , It detects a specific color in each video frame and replaces those pixels with a background image captured earlier. It looks like the cloth region shows whatever was behind you creating the illusion that you're invisible.


important links or information or explanation about the project will be below :

- It is the same principle used in green-screen (chroma key) compositing in movies and weather broadcasts.
    - **chroma key** :  is a visual-effects and post-production technique for compositing (layering) two or more images or video streams together based on color hues (chroma range).
    - **chroma keying** can be done with backgrounds of any colour that are uniform and distinct, but green and blue backgrounds are more commonly used because they differ most distinctly in hue from any human skin colour.

Key Concepts :
        - Color space conversion (BGR → HSV)
        - Color thresholding / masking
        - Bitwise operations (AND, OR, NOT) to combine images based on a mask
        - Morphological transformations for noise cleanup
        - Real-time video frame processing with a webcam

- **kaustubh sadekar** project repo : https://github.com/kaustubh-sadekar/Invisibility_Cloak.git
