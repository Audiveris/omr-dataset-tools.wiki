
This file accompanies the page image file to provide relevant annotations, notably information about
the page itself and its contained symbols.

## Formatted content

We use a specific XML format as described below.

*Element* names begin with an uppercase letter and use camel-shaped names,  
*attribute* names are all lowercase, with dash separator if needed.

**`Annotations`** element is the root element.

* **`version`** attribute provides a *"major.minor"* value, meant to cope with format evolutions.

* **`Source`** element provides information about how the annotations were built. 
Right now, it is a free text element, for example: *"Musescore 2.06"*.
* **`Page`** element gathers global page information:
    * **`Image`** sub-element is a reference to the related image file.
    It is formatted as a `URL`, either relative (which can be as basic as a simple file name) or 
    absolute (to allow access to some remote location).  
    Remark: if ever we need to specify a specific page number in a multi-page image file, we could
    add a **`number`** attribute within the `Image` element, as an *integer* value starting at 1.
    * **`Size`** sub-element defines the page dimension in pixels (using *integer* values).  
        - **`w`** attribute for page width,  
        - **`h`** attribute for page height.
* **`Symbol`** element exists for each symbol contained in the page:
    - **`interline`** attribute provides the interline *integer* value of the related staff
    (this is the vertical distance in pixels between two staff lines, from center to center).
    Interline value is mandatory to normalize the symbol.  
    - **`shape`** attribute provides the name of the symbol shape, like **"`noteheadBlack`"** or 
    **"`accidentalNatural`"**.
    The list of possible names is defined by [OmrShape][OmrShape] Java class.

    * **`Bounds`** sub-element provides the symbol bounding box, a rectangle defined with respect
    to origin chosen at page top-left corner point.
    Bounds attributes are specified as *float* values with a maximum of 3 digits after the dot.
    Such float values are needed to rescale symbol to some predefined interline value.
        - **`x`** attribute for symbol top left abscissa,
        - **`y`** attribute for symbol top left ordinate,
        - **`w`** attribute for symbol width,
        - **`h`** attribute for symbol height.

## Shape names

Java class [OmrShape] defines the enumeration list of all currently supported shape names.
The list is based on a subset of [SMuFL specifications][SMuFL specifications].
We took the precise symbol names used by SMuFL, with a few additions (e.g. for key signature items).

For the time being, `OmrShape` refers only to so-called "fixed-shape symbols", that is symbols that
don't vary in size, once normalized by a predefined interline value. 
This excludes the "varying-shape"  symbols, such as: beams, slurs, endings, brackets, barline 
connectors, etc, (although we included `brace` symbol).

For example, a barline symbol, vertically defined by one staff limits, is a fixed-shape symbol
and is, by the way, already part of OmrShape.
However, a "barline connector", which is the portion going from the bottom line of a staff to the
top line of the next staff below, and which often appears in multi-staff systems, is a varying-shape
symbol.

NOTA: Annotations file is allowed to contain symbols with a name not referred by `OmrShape`.
Such symbols will simply be ignored by the programs (such as classifier training) which work only on
fixed-shape symbols, but may be duly processed by other programs (perhaps interested by such symbols
as full key signatures, slurs, etc).

It is thus important that OMR Dataset, as a reference, remain as open as possible to future uses.
We just ask that the SMuFL name be used if it already exists.

## Example excerpt

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Annotations version="1.0">
    <Source>MuseScore 2.06</Source>
    <Page>
        <Image>mops-1.png</Image>
        <Size w="1191" h="1683"/>
    </Page>
    <Symbol interline="10" shape="accidentalSharp">
        <Bounds x="264.0" y="227.0" w="11.0" h="30.0"/>
    </Symbol>
    <Symbol interline="10" shape="accidentalFlat">
        <Bounds x="227.0" y="213.0" w="9.0" h="25.0"/>
    </Symbol>
    <Symbol interline="10" shape="accidentalNatural">
        <Bounds x="199.0" y="216.0" w="7.0" h="31.0"/>
    </Symbol>
    <Symbol interline="10" shape="stem">
        <Bounds x="901.0" y="243.0" w="1.0" h="57.0"/>
    </Symbol>
    <Symbol interline="10" shape="stem">
        <Bounds x="845.0" y="243.0" w="1.0" h="32.0"/>
    </Symbol>
        ...
        ...
        ...
    <Symbol interline="10" shape="keySharp">
        <Bounds x="94.0" y="412.0" w="11.0" h="30.0"/>
    </Symbol>
    <Symbol interline="10" shape="keySharp">
        <Bounds x="104.0" y="426.0" w="11.0" h="30.0"/>
    </Symbol>
    <Symbol interline="10" shape="keySharp">
        <Bounds x="688.0" y="222.0" w="11.0" h="30.0"/>
    </Symbol>
    <Symbol interline="10" shape="keySharp">
        <Bounds x="698.0" y="237.0" w="11.0" h="30.0"/>
    </Symbol>
        ...
        ...
        ...
    <Symbol interline="10" shape="articTenutoBelow">
        <Bounds x="376.0" y="271.0" w="12.0" h="2.0"/>
    </Symbol>
    <Symbol interline="10" shape="articStaccatissimoAbove">
        <Bounds x="282.0" y="216.0" w="4.0" h="11.0"/>
    </Symbol>
        ...
        ...
        ...
    <Symbol interline="10" shape="flag8thUp">
        <Bounds x="342.0" y="223.0" w="10.0" h="30.0"/>
    </Symbol>
    <Symbol interline="10" shape="flag8thDown">
        <Bounds x="209.0" y="238.0" w="12.0" h="29.0"/>
    </Symbol>
    <Symbol interline="10" shape="augmentationDot">
        <Bounds x="862.0" y="239.0" w="5.0" h="5.0"/>
    </Symbol>
    <Symbol interline="10" shape="augmentationDot">
        <Bounds x="178.0" y="239.0" w="5.0" h="5.0"/>
    </Symbol>
</Annotations>
```


[OmrShape]: https://github.com/Audiveris/omr-dataset-tools/blob/master/src/main/java/org/omrdataset/OmrShape.java
[SMuFL specifications]: https://w3c.github.io/smufl/gitbook/