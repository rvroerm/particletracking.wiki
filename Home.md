# Explanations about the code


This code has been written to complement the capabilities from [Transport](http://aea.web.psi.ch/Urs_Rohrer/MyFtp/) or [Mad](http://mad.web.cern.ch/mad/) and offer a simpler, more user friendly, solution for users interested in the transport of low-energy, low-intensity beams. More specifically, the code neglects effects of synchrotron radiation and space charge effects. This is applicable for the study of proton therapy  and some spectroscopy experiments, among others.

The example used here is a gantry beamline for protons emitted in a laser-plasma mechanism. The code will generate a visualization of the gantry and the traces of the particles that are transmitted through the beamline elements as illustrated below.
![Gantry 2D](https://github.com/rvroerm/particletracking/blob/master/images/Beamline_2D.png)
![Particle traces](https://github.com/rvroerm/particletracking/blob/master/images/Beamline.png)

# Definition of a beamline

## Manual definition of a beamline

For small tests or short beamlines, you can define a beamline manually by specifying each element one by one.
Therefore, you first need to create a _Beamline_ object:
```
my_beamline = Beamline()
```
This creates an empty beamline starting at the _z=0_ coordinate.

You can then add any element defined in the _BL_classes_ file; for instance:
```
drift = BL_Element(length=0.2)
quad1 = Quadrupole(length=0.1, B=0.5, a=0.05, name='Q1')
dipole_1 = Dipole(length=0.5, B=1, aperture_Y=0.1, name='B1')
my_beamline.add_element(drift)
my_beamline.add_element(quad1)
my_beamline.add_element(drift)
my_beamline.add_element(dipole_1)
```

We have generated a beamline with a succession of a drift, a quadrupole, a new drift and a dipole. There are many more parameters that can be set for the magnets and that were left to their default values. We encourage the user to check the classes in _BL_classes_ to see all the available possibilities.


## Generating a beamline from a Transport input file

We are using a similar beamline definition as in Transport (please see the [Transport manual](https://lss.fnal.gov/archive/nal/fermilab-nal-091.pdf) for a detailed description of the formalism). Codes in Transport are numbers followed by a dot, and sometimes followed by other numbers to specify the action to the code. In the current program, the information up to the dot matters.

The interpretation of the Transport input file is coded in the function _create_BL_from_Transport_ and a beamline can by simply created by the following line:
```
my_beamline = create_BL_from_Transport(input_file)
```
where the _input_file_ corresponds to a Transport input file (typically the "C:/TRANS/for001.dat" file, but you can locate it at any place).
The function also offers some optional capabilities. The main one is to scale all the magnetic fields in the beamline in order to study the particle transport at different energies.

To summarize, we describe below the main codes for the elements in the magnetic beamline.

### Drift: 3.0
A drift is a section with no magnetic field. It is coded simply by the following line:
> 3. length ;

### Dipole: 4.0
A dipole is defined by the code 4., with the following properties:
> 4. length B_field gradient /name/ ;

As a example, we use in our input the following line:
> 4. 1.66 1.8 0.5 /B1/ ;

### Pole face of a dipole: 2.0
By default, dipoles are considered to be sector magnets (pole face orthogonal to the beam). Specifying another angle is possible by using the code 2.0 before and/or after the dipole 4.0
> 2.0 pole_face_angle ;

### Vertical aperture of a dipole: 16. 5.
The vertical aperture of the dipoles can be defined once and for all with a line appearing before the first dipole:

> 16.5  vertical_aperture ;

Of course, you can repeat this line in case the aperture changes between successive dipoles.

### Quadrupole: 5.0
A quadrupole is defined by the code 5., with the following properties:
> 5. length pole_tip_field aperture /name/ ;

As a example, we use in our input the following line:
> 5. 0.15 -0.96704 15 /Q1C/ ;

### Solenoid: 19.0
A solenoid is defined by the code 19., with the following properties:
> 19. length field /name/ ;
The aperture of the solenoid can be defined by a code 16. 5. as for a dipole.

### Scanning magnet: (SM
Scanning magnets are not directly described in Transport, but can be added to the input file by using a comment line starting with "(SM":
> (SM  length  field_X  field_Y  aperture_X  aperture_Y ; /name/ )
This line will not be taken into account if running Transport by will be used by the current code.

### Slit: (slit
Slits are not directly described in Transport, but can be added to the input file by using a comment line starting with "(slit", "(slitX", or "SlitY":
> (slit length  opening_left  opening_right material ; /name/ )
The default orientation clips along the X axis. "(slitY" should be used to clip along the Y axis.

The interactions of the proton within the slit are modeled using Highland's formula in the _Highland_ function. Therefore, it is also possible to model a scatterer by using a slit with a zero opening. The material for the slit will determine the scattering angle and the energy offset of the proton (stochastically). At this point, the user can choose between water, tantalum, lexan, carbon, iron, lead or aluminum. Other materials can be added to the _Highland_ function.

 

## Available elements composing the beamline

Magnets, beam lines, particles and beams are defined within their own classes in the _BL_classes_ file.


# Transporting particle beams through a beamline

## Defining the initial beam

A beam is a ensemble of particles. Both entities are defined in the related classes. To characterize the initial beam properties, you have to specify the number of particles and their probability distributions in size, divergence and energy. For example:

```
my_beam = Beam ( nb_part=1000, refE = 150, DeltaE=5, E_dist='uniform2', 
                 DeltaX = 10**-5, DeltaY = 10**-5, size_dist='normal', 
                 DeltaDivX = 0.05, DeltaDivY = 0.05, div_dist='uniform' )
```

The default particle type is protons. There are 4 types of distributions defined in the _Beam_ class:
* _cst_: constant value
* _uniform_: random uniform distribution
* _uniform2_: non-random uniform distribution 
* _normal_: random normal distribution

Other parameters are available in the class. For instance, one can simulate an offset in the beam position versus the central axis of the magnets.

## Simulating the beam transport through the beamline

For each particle in the beam and element in the beamline corresponds a transfer function that describes the transmission of the particle through the element. This can simply be coded by:

```
my_particle.particle_through_BL(my_beamline)
```

Or, for a whole beam, by a loop function

```
for particle in my_beam.particle_list :
        particle.particle_through_BL(my_beamline)
```


# Plotting and representations

Once you have defined your initial beam and the beamline, you can plot the trajectories of all particles using the following function
```
[fig, ax_X, ax_Y] = plot_beam_through_BL(my_beam = my_beam, my_beamline = my_beamline)
```
Particle trajectories are stopped if they hit the edges of one element in the beamline

The _plot_functions.py_ files contains several other functions that represent the beamline geometry, beam distributions at several points in the beamline, and so on.

It is easy to add more representations by extracting the relevant beam statistics at the given point based on the functions in the _Beam_ class.