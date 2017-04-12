___

# Synthetic Images

MuseScore handles numerous scores under their symbolic format and can thus provide most of the 
information needed by the OMR dataset:

* **Any symbol** which is painted on the output score can lead to a symbol annotation containing
its shape name and its bounding box.

* A single symbol name may correspond to different glyphs that differ slightly in their
 **physical appearance**.
An example is the Coda symbol, for which at least two appearances coexist: the classic rather round
shape and another one more rectangular. We bet that we could safely use these two appearances under
the same shape name, and that a properly trained classifier should see them as the same shape.

* Another degree of variation is brought by the use of **different musical fonts**. 
MuseScore can select different fonts and thus produce outputs with slight variations.

We have identified a few limitations that we could not address during the narrow time frame of 
the hackday:

* MuseScore imposes its own score layout which may not cover all layout possibilities found on the 
Internet.

* Some shapes are not printed by MuseScore or are printed as part of larger glyphs.
For example, we identified the case of a repeat sign (the right repeat sign consists in two
vertical dots, followed by a thin barline and a thick barline). 
However, in the case of two-staff parts, MuseScore draws a part-high glyph with embraces the two
staves, will thus 4 repeat dots, etc.
The bounding box of this glyph cannot be used as a symbol box, since it is much higher than the 
typical context window of the symbol classifier.
Some additional computation is needed on MuseScore side in this case. 


