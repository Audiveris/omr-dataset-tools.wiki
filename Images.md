
The image of a sheet of music is recorded as an image file:

* File name extension `.png` and format "png" were used during the hack.
This portable format offers an efficient compression and no support for multi-image file is needed.  
In fact, all major formats should be supported.

* Image type is gray image with each pixel coded on one byte
(gray integer value in 0..255 range, with 0 for full black and 255 for full white).
This is the Java type named `BufferedImage.TYPE_BYTE_GRAY`.
Using gray values (rather than plain black & white binary values) allows to cope with anti-aliasing
effects should the initial image need any rescaling.
* ~~The sheet image is scaled so that the staff interline value (vertical distance measured in pixels 
between 2 staff lines, from center to center) is normalized to a fixed value. 
For the hack, we chose **10 pixels** as the normalizing interline value but we may decide on
another value (20 pixels?).~~  
In fact there is no need to pre-scale the image to any interline value.
Moreover, any interline value(s) can be used, provided that the information is specified in the
related Annotations file.
* ~~A sheet with 2 families of stave sizes should result into 2 images, each normalized so that its 
relevant staves appear with the normalized value, and annotated with the symbols for these staves 
only.~~  
No, a single image file is sufficient, even if various interlines (`spatium`) value are present in
the Annotations file.