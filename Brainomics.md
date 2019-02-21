# The Brainomics project

The Brainomics project is one of the projects chosen by the [Agence nationale de la recherche](http://www.agence-nationale-recherche.fr/) (ANR) in the bioinformatics call of the [Investissements d'Avenir](http://www.agence-nationale-recherche.fr/investissementsdavenir/) program. It is a collaborative R&D project that gathers:
* the [Neurospin](http://joliot.cea.fr/drf/joliot/Pages/Entites_de_recherche/NeuroSpin.aspx) department of CEA,
* [Supelec](http://www.supelec.fr),
* the Laboratoire de physiopathologie des maladies psychiatriques, UMR 894 of INSERM,
* the [UMR CNRS 8203](https://www.gustaveroussy.fr/en/laboratory-for-vectorology-in-anticancer-therapy) at IGR,
* [Logilab](http://www.logilab.fr),
* [Alliance Services Plus](http://www.eolen.com) (AS+),
* [Keosys](http://www.keosys.com/).

## Database Effort

[Logilab](http://www.logilab.fr) and the BrainOmics team at the [Neurospin](http://joliot.cea.fr/drf/joliot/Pages/Entites_de_recherche/NeuroSpin.aspx) department of CEA provide the technical foundation and set up databases mixing imaging, genetics and questionnaire data.

This prototype was developed by V. Michel, D. Papadopoulos, Y. Schwartz and V. Frouin.

We presented a [poster](http://hal-cea.archives-ouvertes.fr/cea-00904768) at the [OHBM](https://www.humanbrainmapping.org) 2013 conference and published a [paper](http://doi.org/10.1016/j.neuroimage.2015.09.052) in NeuroImage.

## Technical details

The initial database site was built upon the [CubicWeb](http://www.cubicweb.org) semantic Web framework.

The source code for that initial site is available on GitHub as the [localizer](https://github.com/neurospin/localizer/) _cube_.

## Ethical issues

All subjects gave their consent to enter a single protocol reviewed by our local ethics committee (CPP). Although the initial protocol did not specifically refer to publishing the data, we worked out a solution. In order to publish the data, we agreed:
* to reencode subject identifiers,
* to deface anatomical MRI data,
* not to expose SNPs.