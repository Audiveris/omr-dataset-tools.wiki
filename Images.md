___

# ".png" Image file

The image of a sheet of music is recorded as an image file:

* File name extension `.png`
* Format "png". This portable format offers an efficient compression and no support for multi-image
file is needed.
* Image type is gray image with each pixel coded on one byte
(gray integer value in 0..255 range, with 0 for full black and 255 for full white).
This is the Java `BufferedImage.TYPE_BYTE_GRAY` type.
Using gray values (rather than plain black & white binary values) allows to cope with anti-aliasing
effects should the initial image need any rescaling.
* The sheet image is scaled so that the staff interline value (vertical distance measured in pixels 
between 2 staff lines, from center to center) is normalized to a fixed value. 
For the hack, we chose **10 pixels** as the normalizing interline value but we may decide on
another value (20 pixels?).
* A sheet with 2 families of stave sizes should result into 2 images, each normalized so that its 
relevant staves appear with the normalized value, and annotated with the symbols for these staves 
only.