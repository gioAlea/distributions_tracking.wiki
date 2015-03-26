The description of an accelerator is fully contained in 4 files: 
* [[fort.2]] (geometry), 
* [fort.3](https://docs.google.com/document/d/16D5lYOq8r0Pk46LmOOnquguUxv0npIHXAyPlzTyoONU/edit?usp=sharing) (tracking parameters and definition of multipole blocks), 
* [[fort.16]] (multipole errors)
* fort.30 (random numbers of the single multipole kick, the horizontal and vertical misalignment and the value of the tilt). This block allows to write out the files # 4, 9, 27, 31 which may serve as the input files # 2, 16, 8 and 30 respectively. The file fort.30 superseeds [[fort.8]] if both files are read in.

N.B: to run 6D simulations it is fundamental to activate the synchrotron oscillations block with ition = 1

> To convert MAD files into SixTrack input a special conversion program mad_6t [15] has been developed (see also 3.1.5). [...]
> A converter has been developed which is directly linked to MAD8. It produces the geometry file # 2; an appendix to the parameter file # 3 which defines which of the multipole errors are switched on; the error file # 16 and the file # 8 which holds the transverse misalignments and the tilt of the nonlinear kick elements. It also produce a file (unit 34) with linear lattice functions, phase advances and multipole strengths needed for resonance calculations for the program SODD.

###Mad_6t converter

[MADX-6T converter](http://frs.home.cern.ch/frs/Xdoc/c6t/c6t.html)
INPUT PARAMETERS

MAD-X input:


N.B: if 6D calculation required, than activate the cavity in the mask file

fort.2
fort.34  (optional)
fort.3	
MAD-X can produce ready-to-use input files for SixTrack : it must be run with LHC lattice and optics files V6.500 (or more recent layouts), 'thin lens' approximation, and the addition of collimators.
Try for example to run it with ` madx < GenerateSixTrInput.madx `

For "perfect" machines, the files produced are fc.2 and fc.34 (optional) which must be renamed (for SixTrack) fort.2, and fort.34.

The file fort.3 is built expressly and found in the examples annexed (see also below).

It has to be kept in mind that MAD-X creates a fort.2 file for SixTrack, dumping all the consecutive linear elements in one BLOC, and all the non linear elements in-between: thus, the CPU time required by matrix multiplications is drastically reduced.