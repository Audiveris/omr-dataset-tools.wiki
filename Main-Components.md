
For the purpose of the hack, we chose a very basic structuring of information.

To manage the information of one sheet of music, say `FooBar`,  we simply use a pair of files:

* `FooBar.png` for the image itself
* `FooBar.xml` for the image annotations

~~Should a sheet exhibit two families of staves, each with a specific scale, then two pairs 
(.png & .xml) should be produced. See the [Images] section.~~  
We now propose that a single `xml` file covers **all** symbols in the music sheet, even if several 
families of staves, each with a specific scale, appear within the sheet.

A collection of unique sheets are addressed by a collection of unique file names, with no further 
structuring.

NOTA: Current Audiveris software (V5) handles a global repository in which sheets are indexed by 
their image, using the image hash-code. This allows to cope with continuous addition of new sheets
without any risk of sheet duplication.
A similar approach could be chosen for the final OMR dataset architecture, if so needed.