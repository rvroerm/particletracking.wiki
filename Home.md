# Explanations about the code

This code has been written to complement the capabilities from [Transport](http://aea.web.psi.ch/Urs_Rohrer/MyFtp/) or [Mad](http://mad.web.cern.ch/mad/) and offer a simpler, more user friendly, solution for users interested in the transport of low-energy, low-intensity beams. More specifically, the code neglects effects of synchrotron radiation and space charge effects. This is applicable for the study of proton therapy  and some spectroscopy experiments, among others.

The example used here is a gantry beamline for protons emitted in a laser-plasma mechanism.


# Definition of a beamline

## Manual definition of a Beamline

## Beam input from Transport file
We are using a similar beamline definition as in Transport (please see the [Transport manual](https://lss.fnal.gov/archive/nal/fermilab-nal-091.pdf) for a detailed description of the formalism). To summarize, we use the following codes

### Initial beam: 1.0


# Classes

Magnets, beam lines, particles and beams are defined within their own classes in the BL_classes file.