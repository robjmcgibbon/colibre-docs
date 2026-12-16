Halo catalogues
=================

At each snapshot output by the simulation, bound objects are identified by grouping
particles based on their spatial and dynamical properties. There are multiple
methods for doing this, but within the
COLIBRE simulations structure is identified
using the HBT-HERONS subhalo finder
`(Forouhar Moreno et al. 2025). <https://ui.adsabs.harvard.edu/abs/2025MNRAS.543.1339F>`__

Once the centres of subhalos and the particles bound to each one have
been identified, they are passed to the SOAP code
`(McGibbon et al. 2025) <https://ui.adsabs.harvard.edu/abs/2025JOSS...10.8252M>`__.
This outputs catalogues containing a large number of properties for different
halo/galaxy definitions, as described within the following pages.

.. tip:: Most users should not need to access the HBT-HERONS catalogues, as the
         SOAP catalogues should contain everything required. The main exceptions
         are if you need to track orphan subhalos after they have merged or
         disrupted (these are not in SOAP), or if you are using the
         :doc:`high cadence runs <../simulations/high_cadence>`, for which
         there are no SOAP catalogues.

.. toctree::
   :maxdepth: 1

   soap_dirs
   soap_halo_variations
   soap_filters
   soap_property_table
   soap_matching
   hbt_merger_trees
   soap_additional

.. note:: Within the cosmological simulation community people refer to both
          "halos" and "subhalos", occasionally in an inconsistent manner.
          Within COLIBRE a halo corresponds to an overdensity of particles, originally found using the 3D FoF algorithm. Each halo contains one or more
          subhalos, which are self-bound collections of particles identified by
          HBT-HERONS. Subhalos can be either centrals (each halo has a single central subhalo,
          and the halo centre is defined as the position of the most bound 
          particle of its central subhalo), or satellites.

.. _hostless_subhalos:

.. note:: Some subhalos are "hostless", meaning HBT-HERONS did not assign them to a
          FoF group (see the `HBT-HERONS documentation
          <https://hbt-herons.strw.leidenuniv.nl/algorithm/host_haloes/#hostless-subhaloes>`__
          for an explanation). Hostless subhalos are treated as
          centrals, so spherical
          overdensity properties are computed for them.
          They can be identified using ``soap.host_halo_index``, which is -1 for
          hostless subhalos. The galaxies they contain would be present in
          observations, so they should be included in samples where possible.

The SOAP source code is available `on github
<https://github.com/SWIFTSIM/SOAP>`__ and the exact git revision which
was used to generate a halo catalogue can be found by inspecting the
``git_hash`` attribute of the ``Code`` group in the HDF5 halo
catalogue file.
