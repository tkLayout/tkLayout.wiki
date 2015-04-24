## The Global Material List

The global material list in _mattab.list_ contains one entry for each available material with some of its properties, namely _density_, _radiation length_ and _interaction length_. The name of this file _must not be changed_, but the user may add materials as needed. This is actually pretty likely, since every material used in a custom material configuration file _must_ also be listed here. The simple reason for this is that the only overlap between the two files are the material tags (which must match in order to cross-reference between the two). The rest of the information is not duplicated anywhere - but all of it is needed by the application.

The file can be found in the _config/_ subfolder of _tkmaterial_ and must not be moved or deleted.

An entry in _mattab.list_ looks fairly straightforward:

_tag density radiationlength interactionlength_
**i.e**
SenSi 2.33 21.82 108.4

The units are always the same, so they don't need to be written explicitly. They are **g/cm<sup>3</sup>** for the density and **g/cm<sup>2</sup>** for radiation and interaction length. The application converts back and forth between them and those in the material configuration file automatically.