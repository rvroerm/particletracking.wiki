# Explanations about the code

This code has been written to complement the capabilities from [Transport](http://aea.web.psi.ch/Urs_Rohrer/MyFtp/) or [Mad](http://mad.web.cern.ch/mad/) and offer a simpler, more user friendly, solution for users interested in the transport of low-energy, low-intensity beams. More specifically, the code neglects effects of synchrotron radiation and space charge effects. This is applicable for the study of proton therapy  and some spectroscopy experiments, among others.

The example used here is a gantry beamline for protons emitted in a laser-plasma mechanism.


# Definition of a beamline

## Manual definition of a Beamline

## Beam input from Transport input file
We are using a similar beamline definition as in Transport (please see the [Transport manual](https://lss.fnal.gov/archive/nal/fermilab-nal-091.pdf) for a detailed description of the formalism). Codes in Transport are numbers followed by a dot, and sometimes followed by other numbers to specify the action to the code. In the current program, the information up to the dot matters.

The interpretation of the Transport input file is coded in the function _create_BL_from_Transport_.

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

### Scanning magnet: (SM
Scanning magnets are not directly described in Transport, but can be added to the input file by using a comment line starting with "(SM":
> (SM  length  field_X  field_Y  aperture_X  aperture_Y ; /name/ )
This line will not be taken into account if running Transport by will be used by the current code.

### Slit: (slit
Slits are not directly described in Transport, but can be added to the input file by using a comment line starting with "(slit", "(slitX", or "SlitY":
> (slit length  opening_left  opening_right material ; /name/ )
The default orientation clips along the X axis. "(slitY" should be used to clip along the Y axis.

The interactions of the proton within the slit are modeled using Highland's formula in the _Highland_ function. Therefore, it is also possible to model a scatterer by using a slit with a zero opening. The material for the slit will determine the scattering angle and the energy offset of the proton (stochastically). At this point, the user can choose between water, tantalum, lexan, carbon, iron, lead or aluminum. Other materials can be added to the function.

# Classes

Magnets, beam lines, particles and beams are defined within their own classes in the _BL_classes_ file.