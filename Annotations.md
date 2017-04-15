
This file accompanies the image file to provide the related annotations: 

* interline value (the normalized value)
* sheet dimension (width and height in pixels)
* list of referenced symbols
    * shape: see the list of possible shape names
    * bounding box: a rectangle definition of (x, y, w, h) values where the origin is the top-left 
corner, with positive x's going to the right and positive y's going to the bottom. 
Symbol bounding box origin (x,y) is defined with respect to sheet origin.

NOTA: all symbol annotations listed here refer to staves with the normalized interline value.
Symbols which refer to staves with a different interline value should be contained in a different 
annotations file.

## Example used during hack

```xml
<?xml version="1.0" encoding="UTF-8"?>
<museScore version="2.06">
  <spatium>10</spatium>
  <Page>
    <size w="1191" h="1683"/>
  </Page>
  <Symbol shape="Sharp">
    <bbox x="264" y="227" w="11" h="30"/>
  </Symbol>
  <Symbol shape="Flat">
    <bbox x="227" y="213" w="9" h="25"/>
  </Symbol>
  <Symbol shape="Natural">
    <bbox x="199" y="216" w="7" h="31"/>
  </Symbol>
  <Symbol shape="Stem">
    <bbox x="901" y="243" w="1" h="57"/>
  </Symbol>
  <Symbol shape="Stem">
    <bbox x="845" y="243" w="1" h="32"/>
  </Symbol>
    ...
    ...
    ...
</museScore>
```

## Remarks

The example above cannot be kept as it is for the target OMR dataset.

Suggested modifications:

* Root element name must be changed from "museScore" for something like "Annotations", together
with a version number to cope with evolutions.

* Element names should consistently start all with an uppercase letter or all with a lowercase 
letter. For the hack we had a mix (museScore, spatium, size, bbox on one
hand and Page, Symbol on the other hand). Should we use camel-shaped names?

* Bounding box values (x, y, w, h) use integer values. Perhaps, as Werner suggested initially :-(,
we should rather use float values to cope with the potential need to rescale an image
(and of course the boxes as well).
This would also keep precise bounding boxes coordinates when initial clean images are distorted.

## List of Shapes

Here below is the list of shape names as used during the hack, sorted by alphabetical order,
except for the very first name ("None" to indicate no valid symbol).

For each shape name, the related Audiveris Shape item is given within parentheses.

    None(Shape.CLUTTER),                                                                                                                                                                                                                                                                            
    ClefF(Shape.F_CLEF),
    ClefFSmall(Shape.F_CLEF_SMALL),
    ClefG(Shape.G_CLEF),
    ClefGSmall(Shape.G_CLEF_SMALL),
    Coda(Shape.CODA),
    CommonTime(Shape.COMMON_TIME),
    CutTime(Shape.CUT_TIME),
    DoubleFlat(Shape.DOUBLE_FLAT),
    DoubleSharp(Shape.DOUBLE_SHARP),
    Flag1Down(Shape.FLAG_1),
    Flag1Up(Shape.FLAG_1_UP),
    Flag1UpSmall(Shape.SMALL_FLAG),
    Flag1UpSmallSlash(Shape.SMALL_FLAG_SLASH),
    Flag2Down(Shape.FLAG_2),
    Flag2Up(Shape.FLAG_2_UP),
    Flag3Down(Shape.FLAG_3),
    Flag3Up(Shape.FLAG_3_UP),
    Flag4Down(Shape.FLAG_4),
    Flag4Up(Shape.FLAG_4_UP),
    Flag5Down(Shape.FLAG_5),
    Flag5Up(Shape.FLAG_5_UP),
    Flat(Shape.FLAT),
    HairpinSegment(Shape.SEGMENT),
    KeyFlat1(Shape.KEY_FLAT_1),
    KeyFlat2(Shape.KEY_FLAT_2),
    KeyFlat3(Shape.KEY_FLAT_3),
    KeyFlat4(Shape.KEY_FLAT_4),
    KeyFlat5(Shape.KEY_FLAT_5),
    KeyFlat6(Shape.KEY_FLAT_6),
    KeyFlat7(Shape.KEY_FLAT_7),
    KeySharp1(Shape.KEY_SHARP_1),
    KeySharp2(Shape.KEY_SHARP_2),
    KeySharp3(Shape.KEY_SHARP_3),
    KeySharp4(Shape.KEY_SHARP_4),
    KeySharp5(Shape.KEY_SHARP_5),
    KeySharp6(Shape.KEY_SHARP_6),
    KeySharp7(Shape.KEY_SHARP_7),
    Marcato(Shape.STRONG_ACCENT),
    Natural(Shape.NATURAL),
    NoteDot(Shape.AUGMENTATION_DOT),
    NoteHeadBlack(Shape.NOTEHEAD_BLACK),
    NoteHeadBlackSmall(Shape.NOTEHEAD_BLACK_SMALL),
    NoteHeadVoid(Shape.NOTEHEAD_VOID),
    NoteHeadVoidSmall(Shape.NOTEHEAD_VOID_SMALL),
    Rest128(Shape.ONE_128TH_REST),
    Rest16(Shape.ONE_16TH_REST),
    Rest2(Shape.HALF_REST),
    Rest32(Shape.ONE_32ND_REST),
    Rest4(Shape.QUARTER_REST),
    Rest64(Shape.ONE_64TH_REST),
    Rest8(Shape.EIGHTH_REST),
    RestBreve(Shape.BREVE_REST),
    RestLong(Shape.LONG_REST),
    RestWhole(Shape.WHOLE_REST),
    Segno(Shape.SEGNO),
    Sharp(Shape.SHARP),
    StaccatoDot(Shape.STACCATO),
    Stem(Shape.STEM),
    Tenuto(Shape.TENUTO),
    Time2_2(Shape.TIME_TWO_TWO),
    Time3_4(Shape.TIME_THREE_FOUR),
    Time3_8(Shape.TIME_THREE_EIGHT),
    Time4_4(Shape.TIME_FOUR_FOUR),
    Time5_4(Shape.TIME_FIVE_FOUR),
    Time6_8(Shape.TIME_SIX_EIGHT),



