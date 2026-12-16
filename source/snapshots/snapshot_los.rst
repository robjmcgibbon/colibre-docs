.. _snapshot_los:

Line-of-sight files
===================

To facilitate the production of mock quasar absorption spectra at
high-cadence without having to read all the data, we frequently save
the SPH particles that overlap with 35 randomly positioned lines
parallel to the :math:`x` axis of the cubic simulation volume and similarly
for the :math:`y` and :math:`z` axes. These "line-of-sight" outputs commence at
expansion factor :math:`a = 0.1` and are produced at 
intervals of :math:`\Delta a = 0.1a`,
yielding 232 output times in total.

Each simulation has a ``los`` directory with one
``los_XXXX.hdf5`` file for each output.
The line-of-sight files can be read with swiftsimio, and
contain all the gas fields present in the snapshots.

These files are made to be used with the Specwizard
(`Arámburo-García et al. 2026
<https://scixplorer.org/abs/2026MNRAS.553g1954A/abstract>`__) code.
See the :doc:`tools page </tools/specwizard>` for a description.

.. _galaxy_sightlines:

Sightlines around galaxies
--------------------------

The line-of-sight files described above have random positions.
To create sightlines near particular galaxies, we provide a
script which extracts them from a snapshot. It takes a list of SOAP
``HaloCatalogueIndex`` values and sightline positions, and selects the same
particles as SWIFT would have. The output can be read by Specwizard, and also
contains the position and velocity of each galaxy, and the impact parameter.
By default it only contains the gas fields which Specwizard needs.
The script requires a full snapshot (not a snipshot).

The script, its tests, and a description of how it works
:download:`can be found here <make_los_file.zip>`.
