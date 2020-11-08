# Explanations about the code

This code has been written to complement the capabilities from [Transport](http://aea.web.psi.ch/Urs_Rohrer/MyFtp/) or [Mad](http://mad.web.cern.ch/mad/) and offer a simpler, more user friendly, solution for users interested in the transport of low-energy, low-intensity beams. More specifically, the code neglects effects of synchrotron radiation and space charge effects. This is applicable for the study of proton therapy  and some spectroscopy experiments, among others.

The example used here is a gantry beamline for protons emitted in a laser-plasma mechanism.


# Definition of a beamline

## Manual definition of a Beamline

## Beam input from Transport file
We are using a similar beamline definition as in Transport (please see the [Transport manual](https://lss.fnal.gov/archive/nal/fermilab-nal-091.pdf) for a detailed description of the formalism). Codes in Transport are numbers followed by a dot, and sometimes followed by other numbers to specify the action to the code. In the current program, the information up to the dot matters.
To summarize, we use the following codes

### Drift: 3.0
A drift is a section with no magnetic field. It is coded simply by the following line:
> 3. length ;

### Dipole: 4.0
A dipole is defined by the code 4., followed by the beam properties:
> 4. length B_field gradient /name/ ;

As a example, we use in our input the following line:
> 4. 1.66 1.8 0.5 /B1/ ;

### Dipole pole face: 2.0
By default, dipoles are considered to be sector magnets (pole face orthogonal to the beam). Specifying another angle is possible by using the code 2.0 before and/or after the dipole 4.0
> 2.0 pole_face_angle ;

### Vertical aperture of dipoles: 16. 5.
The vertical aperture of the dipoles can be defined once and for all with a line appearing before the first dipole:
> 16. 5. vertical_aperture ;
Of course, you can repeat this line in case the aperture changes between successive dipoles.

### Quadrupole: 5.0
A quadrupole is defined by the code 5., followed by the beam properties:
> 5. length pole_tip_field aperture /name/ ;

As a example, we use in our input the following line:
> 5. 0.15 -0.96704 15 /Q1C/ ;
# Classes

Magnets, beam lines, particles and beams are defined within their own classes in the BL_classes file.