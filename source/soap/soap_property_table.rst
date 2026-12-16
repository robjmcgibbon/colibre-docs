SOAP properties table
=====================

The tables below list the (sub)halo properties available within the SOAP catalogues. The first table contains the properties within the ``input_halos`` group.
The second table contains the properties which are calculated for both DMO and HYDRO simulations.
The third table contains the properties which are only calculated for the HYDRO simulations.
The fourth table contains the datasets copied over from the HBT-HERONS and FoF catalogues.
The final table contains properties which are available for the simulations with hybrid AGN feedback, but not for the other runs.
Within each table the properties are sorted based on their filters.
The bottom of the page contains a number of footnotes, which give further explanation as to how different properties are computed.

The first column gives the name of the property when opened using the `swiftsimio library <https://swiftsimio.readthedocs.io/en/latest/soap/index.html>`_. Clicking on each property name will open a dropdown box, which contains information about the dataset within the HDF5 file. The second column gives the filter applied to that property, as described in :doc:`soap_filters`. The third column indicates the halo variations for which this property is available (:avail:`green` if the property is computed for a certain variation, :snaponly:`blue` if the property is available for :ref:`snapshots but not snipshots <snapshot-redshifts>`, :unavail:`red` if not computed for that variation). The variations are as follows:

* ``BS`` - :ref:`bound_subhalo_description`
* ``ES`` - :ref:`exclusive_sphere_description`
* ``IS`` - :ref:`inclusive_sphere_description`
* ``EP`` - :ref:`projected_aperture_description`
* ``SO`` - :ref:`spherical_overdensity_description`

The final column gives a description of the property. Certain properties also contain a link to a footnote at the bottom of this page which gives a full description of how they were calculated.


Input halo properties
---------------------

.. list-table::
   :widths: 25 10 15 50
   :header-rows: 1

   * - Name
     - Filter
     - Variations
     - Description
   * - .. dropdown:: ``input_halos.halo_catalogue_index``

          * **HDF5 name:** ``InputHalos/HaloCatalogueIndex``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Index of this halo in the original halo finder catalogue (first halo has index=0).
   * - .. dropdown:: ``input_halos.halo_centre``

          * **HDF5 name:** ``InputHalos/HaloCentre``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - \-
     - The centre of the subhalo as given by the halo finder. Used as reference for all relative positions. For VR and HBTplus this is equal to the position of the most bound particle in the subhalo.
   * - .. dropdown:: ``input_halos.is_central``

          * **HDF5 name:** ``InputHalos/IsCentral``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Whether the halo finder flagged the halo as central (1) or satellite (0). Hostless subhalos are flagged as central.
   * - .. dropdown:: ``input_halos.number_of_bound_particles``

          * **HDF5 name:** ``InputHalos/NumberOfBoundParticles``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Total number of particles bound to the subhalo.

Dark matter only properties
---------------------------

.. list-table::
   :widths: 25 10 15 50
   :header-rows: 1

   * - Name
     - Filter
     - Variations
     - Description
   * - .. dropdown:: ``centre_of_mass``

          * **HDF5 name:** ``CentreOfMass``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Centre of mass. `[1] <footnote-1_>`_
   * - .. dropdown:: ``centre_of_mass_velocity``

          * **HDF5 name:** ``CentreOfMassVelocity``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** 0.1 km/s accurate
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Centre of mass velocity. `[1] <footnote-1_>`_
   * - .. dropdown:: ``concentration``

          * **HDF5 name:** ``Concentration``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Halo concentration assuming an NFW profile. Minimum particle radius set to softening length `[2] <footnote-2_>`_
   * - .. dropdown:: ``concentration_unsoftened``

          * **HDF5 name:** ``ConcentrationUnsoftened``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Halo concentration assuming an NFW profile. No particle softening. `[2] <footnote-2_>`_
   * - .. dropdown:: ``dark_matter_mass``

          * **HDF5 name:** ``DarkMatterMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total DM mass.
   * - .. dropdown:: ``enclose_radius``

          * **HDF5 name:** ``EncloseRadius``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Radius of the particle furthest from the halo centre
   * - .. dropdown:: ``half_mass_radius_total``

          * **HDF5 name:** ``HalfMassRadiusTotal``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Total half mass radius. `[3] <footnote-3_>`_
   * - .. dropdown:: ``kinetic_energy_total``

          * **HDF5 name:** ``KineticEnergyTotal``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Total kinetic energy of the particles, relative to the centre of mass velocity. `[20] <footnote-20_>`_
   * - .. dropdown:: ``mass_fraction_external``

          * **HDF5 name:** ``MassFractionExternal``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Fraction of mass that is bound to a satellite outside this FoF group. `[4] <footnote-4_>`_
   * - .. dropdown:: ``mass_fraction_satellites``

          * **HDF5 name:** ``MassFractionSatellites``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Fraction of mass that is bound to a satellite in the same FoF group. `[4] <footnote-4_>`_
   * - .. dropdown:: ``maximum_circular_velocity``

          * **HDF5 name:** ``MaximumCircularVelocity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Maximum circular velocity when accounting for particle softening lengths. `[5] <footnote-5_>`_
   * - .. dropdown:: ``maximum_circular_velocity_radius``

          * **HDF5 name:** ``MaximumCircularVelocityRadius``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Radius at which MaximumCircularVelocity is reached.
   * - .. dropdown:: ``maximum_circular_velocity_radius_unsoftened``

          * **HDF5 name:** ``MaximumCircularVelocityRadiusUnsoftened``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Radius at which MaximumCircularVelocityUnsoftened is reached. `[5] <footnote-5_>`_
   * - .. dropdown:: ``maximum_circular_velocity_unsoftened``

          * **HDF5 name:** ``MaximumCircularVelocityUnsoftened``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum circular velocity when not accounting for particle softening lengths. `[5] <footnote-5_>`_
   * - .. dropdown:: ``number_of_dark_matter_particles``

          * **HDF5 name:** ``NumberOfDarkMatterParticles``
          * **Shape:** 1
          * **Type:** uint32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of dark matter particles.
   * - .. dropdown:: ``potential_energy_total``

          * **HDF5 name:** ``PotentialEnergyTotal``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Total potential energy of the subhalo.
   * - .. dropdown:: ``soradius``

          * **HDF5 name:** ``SORadius``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Radius of a sphere satisfying a spherical overdensity criterion.
   * - .. dropdown:: ``total_mass``

          * **HDF5 name:** ``TotalMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total mass.
   * - .. dropdown:: ``angular_momentum_dark_matter``

          * **HDF5 name:** ``AngularMomentumDarkMatter``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{Mpc} \cdot \rm{M}_\odot \cdot \rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total angular momentum of the dark matter, relative to the HaloCentre and DM centre of mass velocity. `[6] <footnote-6_>`_
   * - .. dropdown:: ``dark_matter_inertia_tensor_noniterative``

          * **HDF5 name:** ``DarkMatterInertiaTensorNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - 3D inertia tensor computed in a single interation from the DM mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``dark_matter_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``DarkMatterInertiaTensorReducedNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Reduced 3D inertia tensor computed in a single interation from the DM mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``dark_matter_mass_flow_rate``

          * **HDF5 name:** ``DarkMatterMassFlowRate``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of dark matter particles through spherical shells. Contains 6 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``dark_matter_projected_velocity_dispersion``

          * **HDF5 name:** ``DarkMatterProjectedVelocityDispersion``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the DM along the projection axis, relative to the DM centre of mass velocity. `[8] <footnote-8_>`_
   * - .. dropdown:: ``dark_matter_velocity_dispersion_matrix``

          * **HDF5 name:** ``DarkMatterVelocityDispersionMatrix``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{km}^{2} / \rm{s}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the dark matter. Measured relative to the DM centre of mass velocity. The order of the components of the dispersion tensor is XX YY ZZ XY XZ YZ. `[9] <footnote-9_>`_
   * - .. dropdown:: ``half_mass_radius_dark_matter``

          * **HDF5 name:** ``HalfMassRadiusDarkMatter``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Dark matter half mass radius. `[3] <footnote-3_>`_
   * - .. dropdown:: ``spin_parameter``

          * **HDF5 name:** ``SpinParameter``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Bullock et al. (2001) spin parameter, normalised by the circular velocity at the halo radius. See :ref:`issues_so_spin_parameter`. `[10] <footnote-10_>`_
   * - .. dropdown:: ``total_inertia_tensor_noniterative``

          * **HDF5 name:** ``TotalInertiaTensorNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - 3D inertia tensor computed in a single iteration from the total mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles. `[11] <footnote-11_>`_
   * - .. dropdown:: ``total_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``TotalInertiaTensorReducedNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Reduced 3D inertia tensor computed in a single iteration from the total mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles. `[11] <footnote-11_>`_

Hydrodynamical properties
-------------------------

.. list-table::
   :widths: 25 10 15 50
   :header-rows: 1

   * - Name
     - Filter
     - Variations
     - Description
   * - .. dropdown:: ``atomic_hydrogen_mass``

          * **HDF5 name:** ``AtomicHydrogenMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total gas mass in atomic hydrogen.
   * - .. dropdown:: ``averaged_star_formation_rate``

          * **HDF5 name:** ``AveragedStarFormationRate``
          * **Shape:** 2
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :snaponly:`BS` :snaponly:`ES` :snaponly:`IS` :snaponly:`EP` :snaponly:`SO`
     - Total star formation rate, averaged over past 100Myr (index 0) and past 10Myr (index 1). If the time between this snapshot and the previous one was less than the averaging time, then the value is averaged over the time between the snapshots. `[12] <footnote-12_>`_
   * - .. dropdown:: ``black_holes_dynamical_mass``

          * **HDF5 name:** ``BlackHolesDynamicalMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total BH dynamical mass.
   * - .. dropdown:: ``black_holes_last_event_scalefactor``

          * **HDF5 name:** ``BlackHolesLastEventScalefactor``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Scale-factor of last AGN event.
   * - .. dropdown:: ``black_holes_subgrid_mass``

          * **HDF5 name:** ``BlackHolesSubgridMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total BH subgrid mass.
   * - .. dropdown:: ``black_holes_total_injected_thermal_energy``

          * **HDF5 name:** ``BlackHolesTotalInjectedThermalEnergy``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total thermal energy injected into gas particles by all black holes.
   * - .. dropdown:: ``compton_y``

          * **HDF5 name:** ``ComptonY``
          * **Shape:** 1
          * **Type:** float64
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total Compton y parameter. `[13] <footnote-13_>`_
   * - .. dropdown:: ``dark_matter_centre_of_mass``

          * **HDF5 name:** ``DarkMatterCentreOfMass``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Centre of mass of dark matter.
   * - .. dropdown:: ``diffuse_carbon_mass``

          * **HDF5 name:** ``DiffuseCarbonMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass in carbon that is not contained in dust. `[14] <footnote-14_>`_
   * - .. dropdown:: ``diffuse_iron_mass``

          * **HDF5 name:** ``DiffuseIronMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass in iron that is not contained in dust. `[14] <footnote-14_>`_
   * - .. dropdown:: ``diffuse_magnesium_mass``

          * **HDF5 name:** ``DiffuseMagnesiumMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass in magnesium that is not contained in dust. `[14] <footnote-14_>`_
   * - .. dropdown:: ``diffuse_oxygen_mass``

          * **HDF5 name:** ``DiffuseOxygenMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass in oxygen that is not contained in dust. `[14] <footnote-14_>`_
   * - .. dropdown:: ``diffuse_silicon_mass``

          * **HDF5 name:** ``DiffuseSiliconMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass in silicon that is not contained in dust. `[14] <footnote-14_>`_
   * - .. dropdown:: ``dust_graphite_mass``

          * **HDF5 name:** ``DustGraphiteMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in graphite grains. `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_graphite_mass_in_atomic_gas``

          * **HDF5 name:** ``DustGraphiteMassInAtomicGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in graphite grains in atomic gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_graphite_mass_in_cold_dense_gas``

          * **HDF5 name:** ``DustGraphiteMassInColdDenseGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in graphite grains in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``dust_graphite_mass_in_molecular_gas``

          * **HDF5 name:** ``DustGraphiteMassInMolecularGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in graphite grains in molecular gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_large_grain_mass``

          * **HDF5 name:** ``DustLargeGrainMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in large grains. `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_large_grain_mass_in_cold_dense_gas``

          * **HDF5 name:** ``DustLargeGrainMassInColdDenseGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in large grains in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``dust_large_grain_mass_in_molecular_gas``

          * **HDF5 name:** ``DustLargeGrainMassInMolecularGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in large grains in molecular gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_large_grain_mass_sfrweighted``

          * **HDF5 name:** ``DustLargeGrainMassSFRWeighted``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - The dust mass in large grains, weighted by the SFR of the particles.
   * - .. dropdown:: ``dust_mass``

          * **HDF5 name:** ``DustMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total dust mass.
   * - .. dropdown:: ``dust_silicates_mass``

          * **HDF5 name:** ``DustSilicatesMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in silicate grains. `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_silicates_mass_in_atomic_gas``

          * **HDF5 name:** ``DustSilicatesMassInAtomicGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in silicate grains in atomic gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_silicates_mass_in_cold_dense_gas``

          * **HDF5 name:** ``DustSilicatesMassInColdDenseGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in silicate grains in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``dust_silicates_mass_in_molecular_gas``

          * **HDF5 name:** ``DustSilicatesMassInMolecularGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in silicate grains in molecular gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_small_grain_mass``

          * **HDF5 name:** ``DustSmallGrainMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in small grains. `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_small_grain_mass_in_cold_dense_gas``

          * **HDF5 name:** ``DustSmallGrainMassInColdDenseGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in small grains in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``dust_small_grain_mass_in_molecular_gas``

          * **HDF5 name:** ``DustSmallGrainMassInMolecularGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total dust mass in small grains in molecular gas (estimated from hydrogen). `[15] <footnote-15_>`_
   * - .. dropdown:: ``dust_small_grain_mass_sfrweighted``

          * **HDF5 name:** ``DustSmallGrainMassSFRWeighted``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - The dust mass in small grains, weighted by the SFR of the particles.
   * - .. dropdown:: ``gas_centre_of_mass``

          * **HDF5 name:** ``GasCentreOfMass``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Centre of mass of gas.
   * - .. dropdown:: ``gas_centre_of_mass_velocity``

          * **HDF5 name:** ``GasCentreOfMassVelocity``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** 0.1 km/s accurate
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Centre of mass velocity of gas.
   * - .. dropdown:: ``gas_mass``

          * **HDF5 name:** ``GasMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total gas mass.
   * - .. dropdown:: ``gas_mass_fraction_in_iron``

          * **HDF5 name:** ``GasMassFractionInIron``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :snaponly:`SO`
     - Total gas mass fraction in iron.
   * - .. dropdown:: ``gas_mass_fraction_in_metals``

          * **HDF5 name:** ``GasMassFractionInMetals``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total gas mass fraction in metals.
   * - .. dropdown:: ``gas_mass_fraction_in_oxygen``

          * **HDF5 name:** ``GasMassFractionInOxygen``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :snaponly:`SO`
     - Total gas mass in oxygen.
   * - .. dropdown:: ``gas_mass_in_cold_dense_diffuse_metals``

          * **HDF5 name:** ``GasMassInColdDenseDiffuseMetals``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Sum of the diffuse metal mass in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``gas_mass_in_cold_dense_gas``

          * **HDF5 name:** ``GasMassInColdDenseGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Total mass of gas in cold, dense gas. `[16] <footnote-16_>`_
   * - .. dropdown:: ``gas_temperature``

          * **HDF5 name:** ``GasTemperature``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Mass-weighted mean gas temperature. `[18] <footnote-18_>`_
   * - .. dropdown:: ``gas_temperature_core_excision``

          * **HDF5 name:** ``GasTemperatureCoreExcision``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass-weighted mean gas temperature, excluding the inner excised core. `[19] <footnote-19_>`_
   * - .. dropdown:: ``gas_temperature_without_cool_gas``

          * **HDF5 name:** ``GasTemperatureWithoutCoolGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted mean gas temperature, excluding cool gas with a temperature below 1e5 K. `[18] <footnote-18_>`_
   * - .. dropdown:: ``gas_temperature_without_cool_gas_and_recent_agnheating``

          * **HDF5 name:** ``GasTemperatureWithoutCoolGasAndRecentAGNHeating``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted mean gas temperature, excluding cool gas with a temperature below 1e5 K and gas that was recently heated by AGN. `[18] <footnote-18_>`_
   * - .. dropdown:: ``gas_temperature_without_recent_agnheating``

          * **HDF5 name:** ``GasTemperatureWithoutRecentAGNHeating``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted mean gas temperature, excluding gas that was recently heated by AGN. `[18] <footnote-18_>`_
   * - .. dropdown:: ``half_mass_radius_atomic_hydrogen``

          * **HDF5 name:** ``HalfMassRadiusAtomicHydrogen``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Atomic hydrogen half mass radius.
   * - .. dropdown:: ``half_mass_radius_molecular_hydrogen``

          * **HDF5 name:** ``HalfMassRadiusMolecularHydrogen``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Molecular hydrogen half mass radius.
   * - .. dropdown:: ``half_mass_radius_stars``

          * **HDF5 name:** ``HalfMassRadiusStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Stellar half mass radius. `[3] <footnote-3_>`_
   * - .. dropdown:: ``helium_mass``

          * **HDF5 name:** ``HeliumMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total gas mass in helium.
   * - .. dropdown:: ``hot_gas_mass``

          * **HDF5 name:** ``HotGasMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Total mass of gas with a temperature above 1e5 K.
   * - .. dropdown:: ``hydrogen_mass``

          * **HDF5 name:** ``HydrogenMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total gas mass in hydrogen.
   * - .. dropdown:: ``last_supernova_event_maximum_gas_density``

          * **HDF5 name:** ``LastSupernovaEventMaximumGasDensity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :snaponly:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum gas density at the last supernova event for the last supernova event of each gas particle.
   * - .. dropdown:: ``linear_mass_weighted_diffuse_oxygen_over_hydrogen_of_gas``

          * **HDF5 name:** ``LinearMassWeightedDiffuseOxygenOverHydrogenOfGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Linear sum of the diffuse oxygen over hydrogen ratio of cold dense gas, weighted by the gas mass. `[21] <footnote-21_>`_
   * - .. dropdown:: ``linear_mass_weighted_iron_from_snia_over_hydrogen_of_stars``

          * **HDF5 name:** ``LinearMassWeightedIronFromSNIaOverHydrogenOfStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Linear sum of the iron over hydrogen ratio of stars, weighted by the stellar mass, where only iron from SNIa is included. `[21] <footnote-21_>`_
   * - .. dropdown:: ``linear_mass_weighted_iron_over_hydrogen_of_stars``

          * **HDF5 name:** ``LinearMassWeightedIronOverHydrogenOfStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Linear sum of the iron over hydrogen ratio of stars, weighted by the stellar mass. `[21] <footnote-21_>`_
   * - .. dropdown:: ``linear_mass_weighted_magnesium_over_hydrogen_of_stars``

          * **HDF5 name:** ``LinearMassWeightedMagnesiumOverHydrogenOfStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Linear sum of the magnesium over hydrogen ratio of stars, weighted by the stellar mass. `[21] <footnote-21_>`_
   * - .. dropdown:: ``linear_mass_weighted_oxygen_over_hydrogen_of_gas``

          * **HDF5 name:** ``LinearMassWeightedOxygenOverHydrogenOfGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Linear sum of the total oxygen over hydrogen ratio of cold dense gas, weighted by the gas mass. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_atomic_gas_high_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfAtomicGasHighLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of gas, weighted by the atomic hydrogen mass. Imposes a lower limit of 1.e-3 times solar O/H. See :ref:`issues_hi_h2_weighted_oxygen`. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_atomic_gas_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfAtomicGasLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of gas, weighted by the atomic hydrogen mass. Imposes a lower limit of 1.e-4 times solar O/H. See :ref:`issues_hi_h2_weighted_oxygen`. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_gas_high_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfGasHighLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of cold dense gas, weighted by the gas mass. Imposes a lower limit of 1.e-3 times solar O/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_gas_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfGasLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of cold dense gas, weighted by the gas mass. Imposes a lower limit of 1.e-4 times solar O/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_molecular_gas_high_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfMolecularGasHighLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of gas, weighted by the molecular hydrogen mass. Imposes a lower limit of 1.e-3 times solar O/H. See :ref:`issues_hi_h2_weighted_oxygen`. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_diffuse_oxygen_over_hydrogen_of_molecular_gas_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfMolecularGasLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the diffuse oxygen over hydrogen ratio of gas, weighted by the molecular hydrogen mass. Imposes a lower limit of 1.e-4 times solar O/H. See :ref:`issues_hi_h2_weighted_oxygen`. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_iron_from_snia_over_hydrogen_of_stars_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedIronFromSNIaOverHydrogenOfStarsLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the iron over hydrogen ratio of stars, weighted by the stellar mass, where only iron from SNIa is included. Imposes a lower limit of 1.e-4 times solar Fe/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_iron_over_hydrogen_of_stars_high_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedIronOverHydrogenOfStarsHighLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the iron over hydrogen ratio of stars, weighted by the stellar mass. Imposes a lower limit of 1.e-3 times solar Fe/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_iron_over_hydrogen_of_stars_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedIronOverHydrogenOfStarsLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the iron over hydrogen ratio of stars, weighted by the stellar mass. Imposes a lower limit of 1.e-4 times solar Fe/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_magnesium_over_hydrogen_of_stars_high_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedMagnesiumOverHydrogenOfStarsHighLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the magnesium over hydrogen ratio of stars, weighted by the stellar mass. Imposes a lower limit of 1.e-3 times solar Mg/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``logarithmic_mass_weighted_magnesium_over_hydrogen_of_stars_low_limit``

          * **HDF5 name:** ``LogarithmicMassWeightedMagnesiumOverHydrogenOfStarsLowLimit``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Logarithmic sum of the magnesium over hydrogen ratio of stars, weighted by the stellar mass. Imposes a lower limit of 1.e-4 times solar Mg/H. `[21] <footnote-21_>`_
   * - .. dropdown:: ``luminosity_weighted_mean_stellar_age``

          * **HDF5 name:** ``LuminosityWeightedMeanStellarAge``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc} \cdot \rm{s} / \rm{km}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Luminosity weighted mean stellar age. The weight is the r band luminosity.
   * - .. dropdown:: ``mass_weighted_mean_stellar_age``

          * **HDF5 name:** ``MassWeightedMeanStellarAge``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc} \cdot \rm{s} / \rm{km}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass weighted mean stellar age.
   * - .. dropdown:: ``maximum_dark_matter_circular_velocity``

          * **HDF5 name:** ``MaximumDarkMatterCircularVelocity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum circular velocity calculated using dark matter particles when accounting for particle softening lengths..
   * - .. dropdown:: ``maximum_dark_matter_circular_velocity_radius``

          * **HDF5 name:** ``MaximumDarkMatterCircularVelocityRadius``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Radius at which MaximumDarkMatterCircularVelocity is reached.
   * - .. dropdown:: ``maximum_stellar_birth_density``

          * **HDF5 name:** ``MaximumStellarBirthDensity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum density of gas that was converted into a star particle.
   * - .. dropdown:: ``maximum_stellar_birth_pressure``

          * **HDF5 name:** ``MaximumStellarBirthPressure``
          * **Shape:** 1
          * **Type:** float64
          * **Units:** :math:`\frac{\rm{K}}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum pressure of gas that was converted into a star particle.
   * - .. dropdown:: ``maximum_stellar_birth_temperature``

          * **HDF5 name:** ``MaximumStellarBirthTemperature``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Maximum temperature of gas that was converted into a star particle.
   * - .. dropdown:: ``median_stellar_birth_density``

          * **HDF5 name:** ``MedianStellarBirthDensity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Median density of gas particles that were converted into a star particle.
   * - .. dropdown:: ``median_stellar_birth_pressure``

          * **HDF5 name:** ``MedianStellarBirthPressure``
          * **Shape:** 1
          * **Type:** float64
          * **Units:** :math:`\frac{\rm{K}}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Median pressure of gas particles that were converted into a star particle.
   * - .. dropdown:: ``median_stellar_birth_temperature``

          * **HDF5 name:** ``MedianStellarBirthTemperature``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Median temperature of gas particles that were converted into a star particle.
   * - .. dropdown:: ``minimum_stellar_birth_density``

          * **HDF5 name:** ``MinimumStellarBirthDensity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Minimum density of gas that was converted into a star particle.
   * - .. dropdown:: ``minimum_stellar_birth_pressure``

          * **HDF5 name:** ``MinimumStellarBirthPressure``
          * **Shape:** 1
          * **Type:** float64
          * **Units:** :math:`\frac{\rm{K}}{\rm{Mpc}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Minimum pressure of gas that was converted into a star particle.
   * - .. dropdown:: ``minimum_stellar_birth_temperature``

          * **HDF5 name:** ``MinimumStellarBirthTemperature``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Minimum temperature of gas that was converted into a star particle.
   * - .. dropdown:: ``molecular_hydrogen_mass``

          * **HDF5 name:** ``MolecularHydrogenMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total gas mass in molecular hydrogen.
   * - .. dropdown:: ``most_massive_black_hole_accretion_rate``

          * **HDF5 name:** ``MostMassiveBlackHoleAccretionRate``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Gas accretion rate of most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_averaged_accretion_rate``

          * **HDF5 name:** ``MostMassiveBlackHoleAveragedAccretionRate``
          * **Shape:** 2
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Gas accretion rate of the most massive black hole, averaged over past 100Myr (index 0) and past 10Myr (index 1). If the time between this snapshot and the previous one was less than the averaging time, then the value is averaged over the time between the snapshots. `[12] <footnote-12_>`_
   * - .. dropdown:: ``most_massive_black_hole_formation_scalefactor``

          * **HDF5 name:** ``MostMassiveBlackHoleFormationScalefactor``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.3669{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Scale-factor when most massive black hole was formed.
   * - .. dropdown:: ``most_massive_black_hole_gwmass_loss``

          * **HDF5 name:** ``MostMassiveBlackHoleGWMassLoss``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Cumulative mass lost to GW via BH-BH mergers over the history of the most massive black holes. This includes the mass loss from all the progenitors.
   * - .. dropdown:: ``most_massive_black_hole_id``

          * **HDF5 name:** ``MostMassiveBlackHoleID``
          * **Shape:** 1
          * **Type:** uint64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - ID of most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_injected_thermal_energy``

          * **HDF5 name:** ``MostMassiveBlackHoleInjectedThermalEnergy``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total thermal energy injected into gas particles by the most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_last_event_scalefactor``

          * **HDF5 name:** ``MostMassiveBlackHoleLastEventScalefactor``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.3669{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Scale-factor of last thermal AGN event for most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_mass``

          * **HDF5 name:** ``MostMassiveBlackHoleMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Mass of most massive black hole. `[22] <footnote-22_>`_
   * - .. dropdown:: ``most_massive_black_hole_number_of_agnevents``

          * **HDF5 name:** ``MostMassiveBlackHoleNumberOfAGNEvents``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of thermal AGN events the most massive black hole has had so far
   * - .. dropdown:: ``most_massive_black_hole_position``

          * **HDF5 name:** ``MostMassiveBlackHolePosition``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Position of most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_total_accreted_mass``

          * **HDF5 name:** ``MostMassiveBlackHoleTotalAccretedMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - The total mass accreted by the most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_velocity``

          * **HDF5 name:** ``MostMassiveBlackHoleVelocity``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Velocity of most massive black hole relative to the simulation volume.
   * - .. dropdown:: ``number_of_black_hole_particles``

          * **HDF5 name:** ``NumberOfBlackHoleParticles``
          * **Shape:** 1
          * **Type:** uint32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of black hole particles.
   * - .. dropdown:: ``number_of_gas_particles``

          * **HDF5 name:** ``NumberOfGasParticles``
          * **Shape:** 1
          * **Type:** uint32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of gas particles.
   * - .. dropdown:: ``number_of_star_particles``

          * **HDF5 name:** ``NumberOfStarParticles``
          * **Shape:** 1
          * **Type:** uint32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of star particles.
   * - .. dropdown:: ``spectroscopic_like_temperature``

          * **HDF5 name:** ``SpectroscopicLikeTemperature``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Spectroscopic-like gas temperature. `[23] <footnote-23_>`_
   * - .. dropdown:: ``spectroscopic_like_temperature_core_excision``

          * **HDF5 name:** ``SpectroscopicLikeTemperatureCoreExcision``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{K}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Spectroscopic-like gas temperature. Excludes gas in the inner excised core `[19] <footnote-19_>`_ `[23] <footnote-23_>`_
   * - .. dropdown:: ``star_formation_rate``

          * **HDF5 name:** ``StarFormationRate``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total star formation rate. `[24] <footnote-24_>`_
   * - .. dropdown:: ``star_forming_gas_mass``

          * **HDF5 name:** ``StarFormingGasMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Total mass of star-forming gas. `[24] <footnote-24_>`_
   * - .. dropdown:: ``star_forming_gas_mass_fraction_in_iron``

          * **HDF5 name:** ``StarFormingGasMassFractionInIron``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass fraction in iron for gas that is star-forming. `[24] <footnote-24_>`_
   * - .. dropdown:: ``star_forming_gas_mass_fraction_in_metals``

          * **HDF5 name:** ``StarFormingGasMassFractionInMetals``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :snaponly:`ES` :snaponly:`IS` :avail:`EP` :avail:`SO`
     - Total gas mass fraction in metals for gas that is star-forming. `[24] <footnote-24_>`_
   * - .. dropdown:: ``star_forming_gas_mass_fraction_in_oxygen``

          * **HDF5 name:** ``StarFormingGasMassFractionInOxygen``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :snaponly:`ES` :snaponly:`IS` :unavail:`EP` :unavail:`SO`
     - Total gas mass fraction in oxygen for gas that is star-forming. `[24] <footnote-24_>`_
   * - .. dropdown:: ``stellar_centre_of_mass``

          * **HDF5 name:** ``StellarCentreOfMass``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Centre of mass of stars.
   * - .. dropdown:: ``stellar_centre_of_mass_velocity``

          * **HDF5 name:** ``StellarCentreOfMassVelocity``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** 0.1 km/s accurate
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Centre of mass velocity of stars.
   * - .. dropdown:: ``stellar_initial_mass``

          * **HDF5 name:** ``StellarInitialMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar initial mass.
   * - .. dropdown:: ``stellar_luminosity``

          * **HDF5 name:** ``StellarLuminosity``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar luminosity in the 9 GAMA bands. `[25] <footnote-25_>`_
   * - .. dropdown:: ``stellar_mass``

          * **HDF5 name:** ``StellarMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar mass.
   * - .. dropdown:: ``stellar_mass_fraction_in_iron``

          * **HDF5 name:** ``StellarMassFractionInIron``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar mass fraction in iron.
   * - .. dropdown:: ``stellar_mass_fraction_in_magnesium``

          * **HDF5 name:** ``StellarMassFractionInMagnesium``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Total stellar mass fraction in magnesium.
   * - .. dropdown:: ``stellar_mass_fraction_in_metals``

          * **HDF5 name:** ``StellarMassFractionInMetals``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar mass fraction in metals.
   * - .. dropdown:: ``stellar_mass_fraction_in_oxygen``

          * **HDF5 name:** ``StellarMassFractionInOxygen``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total stellar mass fraction in oxygen.
   * - .. dropdown:: ``thermal_energy_gas``

          * **HDF5 name:** ``ThermalEnergyGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Total thermal energy of the gas. `[26] <footnote-26_>`_
   * - .. dropdown:: ``total_snia_rate``

          * **HDF5 name:** ``TotalSNIaRate``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\frac{\rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Total SNIa rate.
   * - .. dropdown:: ``xray_luminosity``

          * **HDF5 name:** ``XRayLuminosity``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray luminosity in three bands. `[27] <footnote-27_>`_
   * - .. dropdown:: ``xray_luminosity_core_excision``

          * **HDF5 name:** ``XRayLuminosityCoreExcision``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray luminosity in three bands. Excludes gas in the inner excised core `[19] <footnote-19_>`_
   * - .. dropdown:: ``xray_luminosity_core_excision_no_sat``

          * **HDF5 name:** ``XRayLuminosityCoreExcisionNoSat``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray luminosity in three bands. Excludes gas in the inner excised core, and excludes particles bound to satellites
   * - .. dropdown:: ``xray_luminosity_no_sat``

          * **HDF5 name:** ``XRayLuminosityNoSat``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray luminosity in three bands. Excludes particles bound to satellites
   * - .. dropdown:: ``xray_photon_luminosity``

          * **HDF5 name:** ``XRayPhotonLuminosity``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`\frac{\rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray photon luminosity in three bands. `[27] <footnote-27_>`_
   * - .. dropdown:: ``xray_photon_luminosity_core_excision``

          * **HDF5 name:** ``XRayPhotonLuminosityCoreExcision``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`\frac{\rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :snaponly:`SO`
     - Total observer-frame Xray photon luminosity in three bands. Excludes gas in the inner excised core `[19] <footnote-19_>`_
   * - .. dropdown:: ``angular_momentum_baryons``

          * **HDF5 name:** ``AngularMomentumBaryons``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{Mpc} \cdot \rm{M}_\odot \cdot \rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total angular momentum of baryons (gas and stars), relative to the HaloCentre and baryonic centre of mass velocity. `[6] <footnote-6_>`_
   * - .. dropdown:: ``angular_momentum_gas``

          * **HDF5 name:** ``AngularMomentumGas``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{Mpc} \cdot \rm{M}_\odot \cdot \rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total angular momentum of the gas, relative to the HaloCentre and gas centre of mass velocity. `[6] <footnote-6_>`_
   * - .. dropdown:: ``angular_momentum_stars``

          * **HDF5 name:** ``AngularMomentumStars``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{Mpc} \cdot \rm{M}_\odot \cdot \rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total angular momentum of the stars, relative to the HaloCentre and stellar centre of mass velocity. `[6] <footnote-6_>`_
   * - .. dropdown:: ``cold_gas_energy_flow_rate``

          * **HDF5 name:** ``ColdGasEnergyFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Energy flow rate of cold gas particles (:math:`\log T < 3`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``cold_gas_mass_flow_rate``

          * **HDF5 name:** ``ColdGasMassFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of cold gas particles (:math:`\log T < 3`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``cold_gas_momentum_flow_rate``

          * **HDF5 name:** ``ColdGasMomentumFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{Mpc} \cdot \rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Momentum flow rate of cold gas particles (:math:`\log T < 3`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``cool_gas_energy_flow_rate``

          * **HDF5 name:** ``CoolGasEnergyFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Energy flow rate of cool gas particles (:math:`3 < \log T < 5`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``cool_gas_mass_flow_rate``

          * **HDF5 name:** ``CoolGasMassFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of cool gas particles (:math:`3 < \log T < 5`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``cool_gas_momentum_flow_rate``

          * **HDF5 name:** ``CoolGasMomentumFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{Mpc} \cdot \rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Momentum flow rate of cool gas particles (:math:`3 < \log T < 5`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``dark_matter_concentration``

          * **HDF5 name:** ``DarkMatterConcentration``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Concentration of dark matter particles assuming an NFW profile. Minimum particle radius set to softening length `[2] <footnote-2_>`_
   * - .. dropdown:: ``dark_matter_concentration_unsoftened``

          * **HDF5 name:** ``DarkMatterConcentrationUnsoftened``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Concentration of dark matter particles assuming an NFW profile. No particle softening `[2] <footnote-2_>`_
   * - .. dropdown:: ``disc_to_total_gas_mass_fraction``

          * **HDF5 name:** ``DiscToTotalGasMassFraction``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Fraction of the total gas mass that is in the disc. `[28] <footnote-28_>`_
   * - .. dropdown:: ``disc_to_total_stellar_mass_fraction``

          * **HDF5 name:** ``DiscToTotalStellarMassFraction``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Fraction of the total stellar mass that is in the disc. `[28] <footnote-28_>`_
   * - .. dropdown:: ``gas_inertia_tensor_noniterative``

          * **HDF5 name:** ``GasInertiaTensorNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - 3D inertia tensor computed in a single iteration from the gas mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``gas_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``GasInertiaTensorReducedNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Reduced 3D inertia tensor computed in a single iteration from the gas mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``gas_projected_velocity_dispersion``

          * **HDF5 name:** ``GasProjectedVelocityDispersion``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the gas along the projection axis, relative to the gas centre of mass velocity. `[8] <footnote-8_>`_
   * - .. dropdown:: ``gas_velocity_dispersion_matrix``

          * **HDF5 name:** ``GasVelocityDispersionMatrix``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{km}^{2} / \rm{s}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the gas. Measured relative to the gas centre of mass velocity. The order of the components of the dispersion tensor is XX YY ZZ XY XZ YZ. `[9] <footnote-9_>`_
   * - .. dropdown:: ``h2_mass_flow_rate``

          * **HDF5 name:** ``H2MassFlowRate``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of gas particles through spherical shells weighted by H2 fraction. Does not include Helium. Contains 6 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``half_mass_radius_baryons``

          * **HDF5 name:** ``HalfMassRadiusBaryons``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Baryonic (gas and stars) half mass radius.
   * - .. dropdown:: ``half_mass_radius_dust``

          * **HDF5 name:** ``HalfMassRadiusDust``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Dust half mass radius.
   * - .. dropdown:: ``half_mass_radius_gas``

          * **HDF5 name:** ``HalfMassRadiusGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :unavail:`SO`
     - Gas half mass radius. `[3] <footnote-3_>`_
   * - .. dropdown:: ``himass_flow_rate``

          * **HDF5 name:** ``HIMassFlowRate``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of gas particles through spherical shells weighted by HI fraction. Contains 6 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``hot_gas_energy_flow_rate``

          * **HDF5 name:** ``HotGasEnergyFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Energy flow rate of hot gas particles (:math:`7 < \log T`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``hot_gas_mass_flow_rate``

          * **HDF5 name:** ``HotGasMassFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of hot gas particles (:math:`7 < \log T`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``hot_gas_momentum_flow_rate``

          * **HDF5 name:** ``HotGasMomentumFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{Mpc} \cdot \rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Momentum flow rate of hot gas particles (:math:`7 < \log T`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``kappa_corot_baryons``

          * **HDF5 name:** ``KappaCorotBaryons``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Kappa-corot for baryons (gas and stars), relative to the HaloCentre and the centre of mass velocity of the baryons. `[29] <footnote-29_>`_
   * - .. dropdown:: ``kappa_corot_gas``

          * **HDF5 name:** ``KappaCorotGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Kappa-corot for gas, relative to the HaloCentre and the centre of mass velocity of the gas. `[29] <footnote-29_>`_
   * - .. dropdown:: ``kappa_corot_stars``

          * **HDF5 name:** ``KappaCorotStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Kappa-corot for stars, relative to the HaloCentre and the centre of mass velocity of the stars. `[29] <footnote-29_>`_
   * - .. dropdown:: ``kinetic_energy_gas``

          * **HDF5 name:** ``KineticEnergyGas``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total kinetic energy of the gas, relative to the gas centre of mass velocity. `[20] <footnote-20_>`_
   * - .. dropdown:: ``kinetic_energy_stars``

          * **HDF5 name:** ``KineticEnergyStars``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :avail:`SO`
     - Total kinetic energy of the stars, relative to the stellar centre of mass velocity. `[20] <footnote-20_>`_
   * - .. dropdown:: ``metal_mass_flow_rate``

          * **HDF5 name:** ``MetalMassFlowRate``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of gas particles through spherical shells weighted by metal fraction. Contains 6 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``projected_gas_inertia_tensor_noniterative``

          * **HDF5 name:** ``ProjectedGasInertiaTensorNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - 2D inertia tensor computed in a single iteration from the gas mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``projected_gas_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``ProjectedGasInertiaTensorReducedNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Reduced 2D inertia tensor computed in a single iteration from the gas mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``projected_stellar_inertia_tensor_noniterative``

          * **HDF5 name:** ``ProjectedStellarInertiaTensorNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - 2D inertia tensor computed in a single iteration from the stellar mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``projected_stellar_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``ProjectedStellarInertiaTensorReducedNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Reduced 2D inertia tensor computed in a single iteration from the stellar mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``projected_total_inertia_tensor_noniterative``

          * **HDF5 name:** ``ProjectedTotalInertiaTensorNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - 2D inertia tensor computed in a single iteration from the total mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles. `[11] <footnote-11_>`_
   * - .. dropdown:: ``projected_total_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``ProjectedTotalInertiaTensorReducedNoniterative``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Reduced 2D inertia tensor computed in a single iteration from the total mass distribution, relative to the halo centre. Diagonal components and one off-diagonal value as (1,1), (2,2), (1,2). Only calculated when we have more than 20 particles. `[11] <footnote-11_>`_
   * - .. dropdown:: ``stellar_cylindrical_velocity_dispersion``

          * **HDF5 name:** ``StellarCylindricalVelocityDispersion``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - One-dimensional mass-weighted velocity dispersion of the star, in a cylindrical coordinate system where the axes are centred on the halo centre, the z axis is aligned with the mass-weighted stellar angular momentum, and stellar velocities are relative to the stellar centre of mass velocity.
   * - .. dropdown:: ``stellar_inertia_tensor_noniterative``

          * **HDF5 name:** ``StellarInertiaTensorNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{Mpc}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - 3D inertia tensor computed in a single iteration from the stellar mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``stellar_inertia_tensor_reduced_noniterative``

          * **HDF5 name:** ``StellarInertiaTensorReducedNoniterative``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Reduced 3D inertia tensor computed in a single iteration from the stellar mass distribution, relative to the halo centre. Diagonal components and one off-diagonal triangle as (1,1), (2,2), (3,3), (1,2), (1,3), (2,3). Only calculated when we have more than 20 particles.
   * - .. dropdown:: ``stellar_mass_flow_rate``

          * **HDF5 name:** ``StellarMassFlowRate``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of star particles through spherical shells. Contains 6 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``stellar_projected_velocity_dispersion``

          * **HDF5 name:** ``StellarProjectedVelocityDispersion``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :avail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the stars along the projection axis, relative to the stellar centre of mass velocity. `[8] <footnote-8_>`_
   * - .. dropdown:: ``stellar_rotational_velocity``

          * **HDF5 name:** ``StellarRotationalVelocity``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted mean rotational velocity of the stars, in a cylindrical coordinate system where the axes are centred on the halo centre, the z axis is aligned with the mass-weighted stellar angular momentum, and stellar velocities are relative to the stellar centre of mass velocity.
   * - .. dropdown:: ``stellar_velocity_dispersion_matrix``

          * **HDF5 name:** ``StellarVelocityDispersionMatrix``
          * **Shape:** 6
          * **Type:** float32
          * **Units:** :math:`\rm{km}^{2} / \rm{s}^{2}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :avail:`BS` :avail:`ES` :avail:`IS` :unavail:`EP` :unavail:`SO`
     - Mass-weighted velocity dispersion of the stars. Measured relative to the stellar centre of mass velocity. The order of the components of the dispersion tensor is XX YY ZZ XY XZ YZ. `[9] <footnote-9_>`_
   * - .. dropdown:: ``warm_gas_energy_flow_rate``

          * **HDF5 name:** ``WarmGasEnergyFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{3}}{\rm{Mpc} \cdot \rm{s}^{3}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Energy flow rate of warm gas particles (:math:`5 < \log T < 7`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``warm_gas_mass_flow_rate``

          * **HDF5 name:** ``WarmGasMassFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}}{\rm{Mpc} \cdot \rm{s}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Mass flow rate of warm gas particles (:math:`5 < \log T < 7`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_
   * - .. dropdown:: ``warm_gas_momentum_flow_rate``

          * **HDF5 name:** ``WarmGasMomentumFlowRate``
          * **Shape:** 9
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{Mpc} \cdot \rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - general
     - :unavail:`BS` :unavail:`ES` :unavail:`IS` :unavail:`EP` :avail:`SO`
     - Momentum flow rate of warm gas particles (:math:`5 < \log T < 7`) through spherical shells. Contains 9 entries: inflow rate at 0.1R, 0.3R, R, outflow rate at 0.1R, 0.3R, R, fast outflow rate at 0.1R, 0.3R, R. `[7] <footnote-7_>`_

Copied properties
-----------------

.. list-table::
   :widths: 25 10 15 50
   :header-rows: 1

   * - Name
     - Filter
     - Variations
     - Description
   * - .. dropdown:: ``input_halos_hbtplus.depth``

          * **HDF5 name:** ``InputHalos/HBTplus/Depth``
          * **Shape:** 1
          * **Type:** uint64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Level of the subhalo in the merging hierarchy.
   * - .. dropdown:: ``input_halos_hbtplus.host_fofid``

          * **HDF5 name:** ``InputHalos/HBTplus/HostFOFId``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - ID of the host FoF halo of this subhalo. Hostless halos have HostFOFId == -1
   * - .. dropdown:: ``input_halos_hbtplus.last_max_mass``

          * **HDF5 name:** ``InputHalos/HBTplus/LastMaxMass``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - \-
     - Maximum mass of this subhalo across its evolutionary history
   * - .. dropdown:: ``input_halos_hbtplus.last_max_vmax_physical``

          * **HDF5 name:** ``InputHalos/HBTplus/LastMaxVmaxPhysical``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`\rm{km} / \rm{s}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - \-
     - Largest value of maximum circular velocity of this subhalo across its evolutionary history
   * - .. dropdown:: ``input_halos_hbtplus.nested_parent_track_id``

          * **HDF5 name:** ``InputHalos/HBTplus/NestedParentTrackId``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - TrackId of the parent of this subhalo.
   * - .. dropdown:: ``input_halos_hbtplus.snapshot_of_birth``

          * **HDF5 name:** ``InputHalos/HBTplus/SnapshotOfBirth``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Snapshot when this subhalo was formed.
   * - .. dropdown:: ``input_halos_hbtplus.snapshot_of_last_isolation``

          * **HDF5 name:** ``InputHalos/HBTplus/SnapshotOfLastIsolation``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Latest snapshot when this subhalo was a central. -1 if the subhalo has always been a central. For a subhalo which is currently a central but was a satellite in the past it will be equal to the current snapshot. See :ref:`issues_overflow_snapshotindexoflastisolation`
   * - .. dropdown:: ``input_halos_hbtplus.snapshot_of_last_max_mass``

          * **HDF5 name:** ``InputHalos/HBTplus/SnapshotOfLastMaxMass``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Latest snapshot when this subhalo had its maximum mass.
   * - .. dropdown:: ``input_halos_hbtplus.snapshot_of_last_max_vmax``

          * **HDF5 name:** ``InputHalos/HBTplus/SnapshotOfLastMaxVmax``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Latest snapshot when this subhalo had its largest maximum circular velocity.
   * - .. dropdown:: ``input_halos_hbtplus.track_id``

          * **HDF5 name:** ``InputHalos/HBTplus/TrackId``
          * **Shape:** 1
          * **Type:** uint64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Unique ID for this subhalo which is consistent across snapshots.
   * - .. dropdown:: ``input_halos_fof.centres``

          * **HDF5 name:** ``InputHalos/FOF/Centres``
          * **Shape:** 3
          * **Type:** float64
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** 1 pc accurate
     - basic
     - \-
     - Centre of mass of the host FoF halo of this subhalo. Zero for satellite and hostless subhalos.
   * - .. dropdown:: ``input_halos_fof.masses``

          * **HDF5 name:** ``InputHalos/FOF/Masses``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - \-
     - Mass of the host FoF halo of this subhalo. Zero for satellite and hostless subhalos.
   * - .. dropdown:: ``input_halos_fof.radii``

          * **HDF5 name:** ``InputHalos/FOF/Radii``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`a \cdot \rm{Mpc}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - \-
     - Radius of the particle furthest from the FoF centre of mass. Zero for satellite and hostless subhalos. Missing for older runs.
   * - .. dropdown:: ``input_halos_fof.sizes``

          * **HDF5 name:** ``InputHalos/FOF/Sizes``
          * **Shape:** 1
          * **Type:** uint64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Number of particles in the host FoF halo of this subhalo. Zero for satellite and hostless subhalos.
   * - .. dropdown:: ``soap.descendant_index``

          * **HDF5 name:** ``SOAP/DescendantIndex``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Index (within the next snapshot SOAP arrays) of the descendant of this subhalo. This is the subhalo itself if it survives, otherwise the subhalo it merged with. -1 if there is no descendant. See :ref:`soap_descendant_info`. `[30] <footnote-30_>`_
   * - .. dropdown:: ``soap.descendant_type``

          * **HDF5 name:** ``SOAP/DescendantType``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - What happens to this subhalo by the next snapshot. 0: survives, 1: disrupts, 2: sinks, 3: disrupts with no descendant, -1: no catalogue for the next snapshot. See :ref:`soap_descendant_info`. `[30] <footnote-30_>`_
   * - .. dropdown:: ``soap.host_halo_index``

          * **HDF5 name:** ``SOAP/HostHaloIndex``
          * **Shape:** 1
          * **Type:** int64
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Index (within the SOAP arrays) of the top level parent of this subhalo. -1 for hostless halos.
   * - .. dropdown:: ``soap.included_in_reduced_snapshot``

          * **HDF5 name:** ``SOAP/IncludedInReducedSnapshot``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Whether this halo is included in the reduced snapshot.
   * - .. dropdown:: ``soap.progenitor_index``

          * **HDF5 name:** ``SOAP/ProgenitorIndex``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Index (within the previous snapshot SOAP arrays) of the main progenitor of this subhalo. See :ref:`soap_descendant_info`. `[30] <footnote-30_>`_
   * - .. dropdown:: ``soap.subhalo_rank_by_bound_mass``

          * **HDF5 name:** ``SOAP/SubhaloRankByBoundMass``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - \-
     - Ranking by mass of the halo within its parent field halo. Zero for the most massive halo in the field halo.

.. _soap_hybrid_properties:

Hybrid properties
-----------------

These are properties which are only available in SOAP catalogues for the simulations with hybrid AGN feedback.

.. list-table::
   :widths: 25 10 15 50
   :header-rows: 1

   * - Name
     - Filter
     - Variations
     - Description
   * - .. dropdown:: ``black_holes_total_injected_jet_energy``
 
          * **HDF5 name:** ``BlackHolesTotalInjectedJetEnergy``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Total jet energy injected into gas particles by all black holes.
   * - .. dropdown:: ``most_massive_black_hole_accretion_mode``
 
          * **HDF5 name:** ``MostMassiveBlackHoleAccretionMode``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Accretion flow regime of the most massive black hole. 0 - Thick disk, 1 - Thin disk, 2 - Slim disk
   * - .. dropdown:: ``most_massive_black_hole_injected_jet_energy_by_mode``
 
          * **HDF5 name:** ``MostMassiveBlackHoleInjectedJetEnergyByMode``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - The total energy injected in the kinetic jet AGN feedback mode by the mostmassive black hole, split by accretion mode. The components correspond to the jet energy dumped in the thick, thin and slim disc modes, respectively.
   * - .. dropdown:: ``most_massive_black_hole_last_jet_event_scalefactor``
 
          * **HDF5 name:** ``MostMassiveBlackHoleLastJetEventScalefactor``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.3669{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Scale-factor of last jet event for most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_number_of_agnjet_events``
 
          * **HDF5 name:** ``MostMassiveBlackHoleNumberOfAGNJetEvents``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of jet events the most massive black hole has had so far
   * - .. dropdown:: ``most_massive_black_hole_number_of_mergers``
 
          * **HDF5 name:** ``MostMassiveBlackHoleNumberOfMergers``
          * **Shape:** 1
          * **Type:** int32
          * **Units:** dimensionless
          * **Compression:** no compression
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Number of mergers experienced by the most massive black hole.
   * - .. dropdown:: ``most_massive_black_hole_injected_jet_energy_by_mode``

          * **HDF5 name:** ``MostMassiveBlackHoleInjectedJetEnergyByMode``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - The total energy injected in the kinetic jet AGN feedback mode by the mostmassive black hole, split by accretion mode. The components correspond to the jet energy dumped in the thick, thin and slim disc modes, respectively.
   * - .. dropdown:: ``most_massive_black_hole_spin``

          * **HDF5 name:** ``MostMassiveBlackHoleSpin``
          * **Shape:** 1
          * **Type:** float32
          * **Units:** dimensionless
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - Dimensionless spin of the most massive black hole. Negative values indicate retrograde accretion.
   * - .. dropdown:: ``most_massive_black_hole_total_accreted_masses_by_mode``

          * **HDF5 name:** ``MostMassiveBlackHoleTotalAccretedMassesByMode``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \rm{M}_\odot`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - The total mass accreted by the most massive black hole in each accretion mode. The components correspond to the mass accreted in the thick, thin and slim disc modes, respectively.
   * - .. dropdown:: ``most_massive_black_hole_wind_energy_by_mode``

          * **HDF5 name:** ``MostMassiveBlackHoleWindEnergyByMode``
          * **Shape:** 3
          * **Type:** float32
          * **Units:** :math:`10^{10}\ \frac{\rm{M}_\odot \cdot \rm{km}^{2}}{\rm{s}^{2}}`
          * **Compression:** :math:`1.36693{\rm{}e}10 \rightarrow{} 1.367{\rm{}e}10`
     - basic
     - :avail:`BS` :avail:`ES` :avail:`IS` :avail:`EP` :avail:`SO`
     - The total energy launched into accretion disc winds by the most massive black hole, split by accretion mode. The components correspond to the radiative energy dumped in the thick, thin and slim disc modes, respectively.

Footnotes
---------

.. _footnote-1:

**[1]** **The centre of mass and centre of mass velocity** are computed using all
particle types except neutrinos.

.. _footnote-2:

**[2]** **The concentration** is computed using the
method described in `Wang et al. (2024) <https://ui.adsabs.harvard.edu/abs/2024MNRAS.52710760W>`_, but using a fifth order polynomial fit to
the R1-concentration relation for :math:`1<c<1000`. Therefore, we set a floor of 1 and
a ceiling of 1000 for the values calculated by SOAP. This method assumes halos have
an NFW profile, and is only calculated for the
following SO variations: 200 crit, 200 mean, and BN98.
The first moment of the density distribution, :math:`R1`, can be estimated from
the concentration. From :math:`R1` the Einasto concentration can be calculated. It
also possible to estimate other properties, such as :math:`v_{max}`, by using the :math:`R1`
value and assuming an NFW profile.

.. _footnote-3:

**[3]** **The half mass radius** is determined by linear interpolation of the
cumulative mass profile obtained after sorting all particles by radius. For the projected apertures, SOAP 
uses the 2D radius (distance to the projection axis) instead of the 3D radius.

.. _footnote-4:

**[4]** **The satellite mass fractions** is obtained by summing the masses of all
particles within the inclusive sphere that are bound to a subhalo that is not the central subhalo, and 
dividing this by :math:`M_{SO}`. This uses the same membership information as is used to decide what 
particles need to be included in the exclusive sphere and projected aperture properties. For MassFractionSatellites
we only consider particles with the same FoF ID as the most bound particle in the central subhalo. For
MassFractionExternal we include all particles with a FoF ID not equal to the most bound particle in the central subhalo.

.. _footnote-5:

**[5]** **The maximum circular velocity and the radius where it is reached** are
computed using

.. math::

   v_{\rm{}max} = \sqrt{\frac{G M(\leq{}r)}{r}},

where the cumulative mass :math:`M(r)` includes all particles within the radius :math:`r`, and includes the
contribution of the particle(s) at :math:`r=0`. The radius is computed relative to the halo centre.
The softened :math:`v_{max}` value is calculated using the same method, except that the particle
radius has a floor equal to the softening length. An alternative way to calculate :math:`v_{max}`
is to estimate it from the halo concentration by assuming an NFW profile. We store the radius of the
unsoftened maximum circular velocity. If the softened and unsoftened maximum circular velocities are
equal, then their radii will also be equal. If the values are not equal, then the radius of the
softened maximum circular velocity will be the simulation softening length.
Note that the softened vmax is :math:`*not*` the :math:`v_{max}` computed using a softened potential.

.. _footnote-6:

**[6]** **The angular momentum** of gas, dark matter, or stars is computed relative to
the halo centre and the centre of mass velocity of that particular component, and not to the 
total centre of mass velocity. The full expression is

.. math::

   \vec{L}_{\rm{}comp} = \sum_{i={\rm{}comp}} m_i \left(\vec{x}_{r,i} \times{} \vec{v}_{{\rm{}comp},r,i} \right),

with the sum :math:`i` over all particles of that particular component (bound to the halo), and

.. math::

   \vec{x}_{r,i} = \vec{x}_i - \vec{x}_{\rm{}cop},

.. math::

   \vec{v}_{{\rm{}comp},r,i} = \vec{v}_i - \vec{v}_{\rm{}com,comp},

where

.. math::

   \vec{v}_{\rm{}com,comp} = \frac{\sum_{i={\rm{}comp}} m_i \vec{v}_i}{\sum_{i={\rm{}comp}} m_i}.

We also compute the angular momentum for baryons, where the sum is then over both gas and star 
particles.


.. _footnote-7:

**[7]** **The flow rates** are computed for three spherical
shells: :math:`R` = :math:`f R_{SO}` with :math:`f = 0.1, 0.3, 1`. In all cases the width of the
spherical shell is given by :math:`dR = 0.1 R`.

For each particle :math:`i` within the shell we calculate their radial velocity as

.. math::

   v_{r,i} = (\underline{v_i} - \underline{v_{COM}}) \cdot \underline{\hat{r}} - \dot{R}

where :math:`v_i` is the velocity of the particle, :math:`v_{COM}` is the
centre of mass velocity of all particles within :math:`R` (therefore we use a different value
for each spherical shell). The final term accounts for the "pseudo-evolution" of the halo
radius and is given by

.. math::

   \dot{R} = -\frac{1}{3} f R_{SO} H \frac{\mathrm{d} \ln \rho_{\rm ref}}{\mathrm{d} \ln a},

where :math:`\rho_{\rm ref}` is the reference density used to define the SO radius. Since
this depends on the SO definition, we can write :math:`\dot{R} = c f R_{SO} H` with

.. math::

   c = \begin{cases}
       1 & \Delta_{m} \; ({\rm e.g.} \; 200_{m}) \\[4pt]
       \frac{2}{3} \left( 2 \Omega_r + \frac{3}{2} \Omega_m \right) & \Delta_{c} \; ({\rm e.g.} \; 200_{c}, 500_{c}) \\[4pt]
       \frac{1}{3} \left[ 2 \left( 2 \Omega_r + \frac{3}{2} \Omega_m \right) - \frac{\mathrm{d} \ln \Delta_{BN}}{\mathrm{d} \ln a} \right] & BN98
   \end{cases}

where :math:`\Delta_{BN}` is the Bryan & Norman (1998) critical density multiple. The density
parameters are evaluated at the redshift of the snapshot, not at :math:`z=0`.
Older SOAP catalogues used an incorrect version of this correction, see :ref:`issues_flow_rate_pseudo_evolution`.

This is required since accretion rates are often measured by subtracting
the halo mass between consecutive snapshots and dividing by the time interval.
To be consistent with this method we must consider that the virial radius is
defined w.r.t background density (which decreases in time). Hence, the virial radius actually moves
outward with a velocity that we can compute analytically. This means that static
particles at the virial radius actually become inflowing. The expression is derived by taking the partial
differential of the analytic expression for :math:`R_{SO}` w.r.t. time at fixed :math:`M_{SO}`.
Note that :math:`v_{r,i}` does not include the Hubble flow relative to the halo centre.

To calculate the mass inflow (outflow) rate
we compute the following sum over particles within the spherical shell which satisfy
:math:`v_{r,i} < 0` (:math:`v_{r,i} > 0`),

.. math::

   \frac{1}{dR} \sum_{i} m_i v_{r, i},

where :math:`m_i` is the mass of particle :math:`i`. For energy flow rates the sum is

.. math::

   \frac{1}{dR} \sum_{i} m_i v_{r, i} \left(\frac{v_i^2}{2} + u_i\right),

where :math:`u_i` is the internal energy per unit mass and :math:`v_i` is the total 3D velocity
relative to the center of mass velocity. For momentum flow rates the sum is

.. math::

   \frac{1}{dR} \sum_{i} m_i \left(v_{r,i}^2 + \frac{c_s^2}{\gamma}\right),

where :math:`c_s` is the sound speed and :math:`\gamma{} = 5/3` (the second term accounts for pressure).
For the gas phases we also calculate "fast outflow" rates.
These are calculated by using the equations above, but only for particles that satisfy :math:`v_{r,i} > V_{max} / 4`,
where :math:`V_{max}` is the maximum circular velocity of the halo. The flow rates are always positive,
so to compute the net rate you must subtract the inflow rate from the outflow rate.
Flow rates are calculated for all SO definitions except those with a radius that is a multiple of another SO radius.
To calculate the total gas flow rate the individual phases should be summed together.

.. _footnote-8:

**[8]** **The projected velocity dispersion** is computed along the projection axis.
Along this axis the velocity is a 1D quantity, so the velocity dispersion is simply a scalar.

.. _footnote-9:

**[9]** **The velocity dispersion matrix** is defined as

.. math::

   V_{\rm{}disp,comp} = \frac{1}{\sum_{i={\rm{}comp}} m_i} \sum_{i={\rm{}comp}} m_i \vec{v}_{{\rm{}comp},r,i}\vec{v}_{{\rm{}comp},r,i},

where we compute the relative velocity as before, i.e. w.r.t. the centre of mass velocity of the particular 
component of interest. While it is strictly speaking a :math:`3 \times 3` matrix, there are only 6 independent 
components. We use the following convention to output those 6 components as a 6-element array:

.. math::

   V'_{\rm{}disp} = \begin{pmatrix}
       V_{xx} & V_{yy} & V_{zz} & V_{xy} & V_{xz} & V_{yz}
       \end{pmatrix}.

Other velocity dispersion definitions can be derived from this general form. The one-dimensional velocity dispersion can be calculated as

.. math::

   \sigma = \sqrt{\frac{V_{xx} + V_{yy} + V_{zz}}{3}}

.. _footnote-10:

**[10]** **The spin parameter** is computed following `Bullock et al. (2001) <https://ui.adsabs.harvard.edu/abs/2001ApJ...555..240B>`_:

.. math::

   \lambda{} = \frac{|\vec{L}_{\rm{}tot}|}{\sqrt{2}M v_{\rm{}circ}(R) R},

where :math:`L_{tot}` is the total angular momentum of all particles within radius :math:`R`, :math:`M` their
total mass, and :math:`v_{circ}(R) = \sqrt{GM/R}` the circular velocity at :math:`R`. The angular momentum is
computed relative to the halo centre and the total centre of mass velocity. For spherical overdensities :math:`R` is
the SO radius, so that :math:`\lambda{} = |\vec{L}_{\rm{}tot}| / \sqrt{2GM^3R}`. Since subhalos do not have a natural
radius associated with them, we use the radius where the softened :math:`v_{max}` is reached, in which case
:math:`v_{circ}(R) = v_{max}`.
Older SOAP catalogues normalised the spherical overdensity values by :math:`v_{max}`, see :ref:`issues_so_spin_parameter`.

.. _footnote-11:

**[11]** **The inertia tensor** for a set of particles is computed as

.. math::

   I_{ij} = \frac{1}{\sum_k m_k} \sum_k m_k \; r_{k,i} \; r_{k, j}

where the index :math:`k` loops over all particles, :math:`m_k` is the mass of particle :math:`k`, and :math:`r_{k, i}` is the :math:`i`-component of the position vector of particle :math:`k` relative to the halo centre. We first compute the inertia tensor using all particles within a sphere (with radius equal to the aperture size, except for subhalos where we use the half mass radius of the particles). This is the tensor we output in the non-iterative case. In the iterative case we construct an ellipsoid with a volume equal to the initial sphere, but whose shape is given by the inertia tensor. We then recalculate the inertia tensor using only the particles within the ellipsoid. This process is repeated until the value of the :math:`q` parameter converges, or we reach 20 iterations. If at any point during the iterations there is only a single particle within the ellipsoid, we return zero. For projected apertures the process is similar, except we use circles and ellipses in the projected plane to determine which particles to include.

The reduced inertia tensor is calculated as

.. math::

   I_{ij} = \frac{1}{\sum_k m_k} \sum_k m_k \; r_{k,i} \; r_{k, j} \; r_{k}^{-2}

where :math:`r_k` is the radial distance of the particle.

We do not calculate the inertia tensor if there are fewer than 20 particles within the initial sphere.

When calculating the inertia tensor for a bound subhalo we use a sphere with a radius equal to 10 times the half mass radius of the particles being considered.

.. _footnote-12:

**[12]** **Averaged quantities** are calculated by accumulating the quantity over the 100 Myr/10 Myr
that precedes the writing of a snapshot, and then normalizing.
For example, for SFR, we start a clock precisely 100 Myr (index 0) or 10 Myr (index 1) before a snapshot dump,
accumulate SFR * dt at each step during that window, and then divide by 100 Myr or 10 Myr at the point of writing.
If the time interval between consecutive snapshots is less than 100/10 Myr,
the averaging window is instead set equal to the interval, and the accumulated quantity is normalized accordingly.
Older SOAP catalogues did not include the contribution of star particles in ``AveragedStarFormationRate``, see :ref:`issues_averaged_sfr_stars`.

.. _footnote-13:

**[13]** **The Compton y parameter** is computed as in `McCarthy et al. (2017) <https://ui.adsabs.harvard.edu/abs/2017MNRAS.465.2936M>`_:

.. math::

   y \, {d_A}^2(z) = \sum_i \frac{\sigma{}_T}{m_e c^2} n_{e,i} k_B T_{e,i} V_i,

where :math:`d_A(z)` is the angular diameter distance, :math:`\sigma{}_T` is the Thomson cross section, :math:`m_e` the electron mass, :math:`c` the speed of light and :math:`k_B` the 
Boltzmann constant. :math:`n_{e,i}` and :math:`T_{e,i}` are the electron number density and electron temperature for gas 
particle :math:`i`, while :math:`V_i=m_i/\rho{}_i` is the SPH volume element that turns the sum over all particles :math:`i` 
within the inclusive sphere into a volume integral. Note that the snapshot already contains the individual 
:math:`y_i` values for the SPH particles.

.. _footnote-14:

**[14]** **Diffuse element masses are computed** by computing the corresponding element
mass and then subtracting from that the mass of this element that is contained in dust. The latter is obtained 
directly from the dust model by multiplying the corresponding dust grain mass with an appropriate dust 
composition fraction which is stored as metadata in the snapshot file.

.. _footnote-15:

**[15]** **Dust quantities assume a six element dust model** with one type of graphite
grains and two types of silicate grains, each of which has two size bins. The dust mass fractions are
then based on the ``DustMassFractions`` dataset in the snapshot, assuming the following order of the
six columns:

#. Large graphite grains
#. Large silicate grains of type 1
#. Large silicate grains of type 2
#. Small graphite grains
#. Small silicate grains of type 1
#. Small silicate grains of type 2

The total graphite mass, ``DustGraphiteMass``, is then for example calculated by summing the masses 
contained in columns 0 and 3.

The mass of dust in molecular gas is defined as

.. math::

   \sum_i m_d \frac{m_{\rm{H}_2,i}}{m_{\rm{H}, i}}

where :math:`m_d` is the dust mass of particle :math:`i`, :math:`m_{H_2,i}` is the molecular hydrogen mass of the particle,
and :math:`m_{H,i}` is the total hydrogen mass of the particle. A similar expression is used for the mass of dust in atomic gas.

.. _footnote-16:

**[16]** **Cold dense gas particles** are particles with :math:`T < 10^{4.5}\mathrm{K}` and :math:`n_{H} > 10^{-1} \mathrm{cm}^{-3}`,
where :math:`n_{H} = \rho / m_{H}`, with :math:`\rho` the gas density, and :math:`m_{H}` is the mass of a hydrogen atom.

.. _footnote-18:

**[18]** **The mass-weighted temperature** is computed as

.. math::

   T = \frac{1}{\sum_i m_i} \sum_i m_i T_i,

and the ``GasTemperatureWithoutRecentAGNHeating`` variant uses the same definition, but excludes particles 
that satisfy

.. math::

   \verb+LastAGNFeedbackScaleFactors+_i \geq{} a(t - 15{\rm{}Myr})

where :math:`t` is the cosmic time, and :math:`a()` gives the scale factor as a function of time.

.. _footnote-19:

**[19]** **Core excised quantities** exclude the inner region of the halo when computing the quantity.
Any core excised calculation only uses the particles
for which

.. math::

   0.15 R_{500c} \leq \mathbf{r} \leq R_{500c}

.. _footnote-20:

**[20]** **The kinetic energy** is computed using the velocities relative to the centre of mass velocity of all the particles in the aperture. The Hubble flow is included when computing the velocities.

.. _footnote-21:

**[21]** **Metallicity** values are calculated using two different ways to average over the particles being considered.

LinearMassWeighted properties, :math:`Z_{lin}`, are calculated as (using O/H as an example)

.. math::

   Z_{\mathrm{lin,O/H}} = \frac{1}{\sum_i m_i} \sum_i m_i \frac{n_{\mathrm{O},i}}{n_{\mathrm{H},i}}

where :math:`m_i` is the particle mass, :math:`n_{O,i}` is the number density of oxygen for particle :math:`i`, and :math:`n_{H,i}` is the number density of hydrogen for particle :math:`i`.
When calculating gas metallicity we only sum over particles which are cold (:math:`T_i < 10^{4.5}\mathrm{K}`) and dense (:math:`n_{H,i} > 10^{-1} \mathrm{cm}^{-3}`).

LogarithmicMassWeighted properties, :math:`Z_{log}`, are calculated as

.. math::

   \log_{10}Z_{\mathrm{log,O/H}} = \frac{1}{\sum_i m_i} \sum_i m_i \: \log_{10} \left[ \max \left( \frac{n_{O,i}}{n_{H,i}}, f\frac{n_{O,\odot}}{n_{H,\odot}} \right) \right]

where :math:`\frac{n_{O,\odot}}{n_{H,\odot}}` is the solar ratio of oxygen to hydrogen, and :math:`f` is either :math:`10^{-3}` (high limit) or :math:`10^{-4}` (low limit). The max function is required to stop us getting infinities for particles with no oxygen.

.. _footnote-22:

**[22]** **The most massive black hole** is identified based using subgrid masses of the black holes.

.. _footnote-23:

**[23]** **The spectroscopic-like temperature** is computed as

.. math::

   T_{SL} = \frac{\sum_i \rho_i m_i T_i^{1/4}}{\sum_i \rho_i m_i T_i^{-3/4}}

.. _footnote-24:

**[24]** **When distinguishing between star-forming and non star-forming gas and computing the total star formation rate,** we have to be careful about the interpretation of the
``StarFormationRates`` dataset in the snapshots, since negative values in that dataset are used to store 
another quantity, the last scale factor when that particular gas particle was star-forming. Star-forming gas 
is then gas for which ``StarFormationRates`` is strictly positive, and the total star formation rate is the 
sum of only the strictly positive values.

.. _footnote-25:

**[25]** **Luminosities are given in the GAMA bands** and always using the same order
as in the snapshots: u, g, r, i, z, Y, J, H, K. These are rest-frame dust-free
AB-luminosities of the star particles. These were computed using the `Bruzual \& Charlot 2003 <https://ui.adsabs.harvard.edu/abs/2003MNRAS.344.1000B>`_
(GALAXEV) models convolved with different filter bands and interpolated in
log-log (f(log(Z), log(age)) = log(flux)) as used in the dust-free modelling
of Trayford et al. (2015). The luminosities are given in dimensionless
units. They have been divided by 3631 Jy already, i.e. they can be turned
into absolute AB-magnitudes (rest-frame absolute maggies) directly by
applying -2.5 log10(L) without additional corrections.

.. _footnote-26:

**[26]** **The thermal energy** of the gas is computed from the density and pressure.
The relevant equation is

.. math::

   u = \frac{P}{(\gamma{}-1)\rho{}},

with :math:`\gamma{}=5/3`.

.. _footnote-27:

**[27]** **X-ray quantities are** computed directly from the X-ray datasets in the
snapshot. They are either in the emission rest-frame, or in the observed-frame of a :math:`z=0` observer, using
the redshift of the snapshot as the emission redshift . The three bands are always given in the same 
order as in the snapshot:

#. eROSITA low/soft (:math:`0.2-2.3` keV)
#. eROSITA high/hard (:math:`2.3-8` keV)
#. ROSAT (:math:`0.5-2` keV)

.. _footnote-28:

**[28]** **DiscToTotal fractions** are computed as

.. math::

   D/T = 1 - \frac{2 M_{\rm{}corot}}{M_{\rm{}Tot}},

where :math:`M_{corot}` is the sum of the mass of the counter-rotating particles,
and :math:`M_{Tot}` is the total mass of particles. This can lead to negative values,
e.g. if there are a small number of particles moving quickly in one direction, and
a larger number of particles moving slowly in the opposite direction. In this case
the larger number of particles could be marked as counter-rotating since the net
angular momentum is dominated by the small number of rapidly rotating particles.

.. _footnote-29:

**[29]** **Kappa-corot** is computed as in `Correa et al. (2017) <https://ui.adsabs.harvard.edu/abs/2017MNRAS.472L..45C>`_:

.. math::

   \kappa_{\rm{}corot,comp} = \frac{K_{\rm{}corot,comp}}{K_{\rm{}comp}},

with the kinetic energy given by

.. math::

   K_{\rm{}comp} = \frac{1}{2} \sum_{i={\rm{}comp}} m_i |\vec{v}_{{\rm{}comp},r,i}|^2,

the corotational kinetic energy given by

.. math::

   K_{\rm{}corot,comp} = \sum_{i={\rm{}comp}} \begin{cases}
       K_{{\rm{}rot,comp},i}, &L_{{\rm{}comp},p,i} > 0, \\
       0, &L_{{\rm{}comp},p,i} \leq{} 0, \\
       \end{cases}

the corotational kinetic energy given by

.. math::

   K_{\rm{}corot,comp} = \sum_{i={\rm{}comp}} \begin{cases}
       K_{{\rm{}rot,comp},i}, &L_{{\rm{}comp},p,i} > 0, \\
       0, &L_{{\rm{}comp},p,i} \leq{} 0, \\
       \end{cases}

the rotational kinetic energy given by

.. math::

   K_{{\rm{}rot,comp},i} = \frac{1}{2} \frac{L_{{\rm{}comp},p,i}^2}{m_i R_i^2},

the projected angular momentum along the angular momentum direction given by

.. math::

   L_{{\rm{}comp},p,i} = \vec{L}_i \frac{\vec{L}_{\rm{}comp}}{|\vec{L}_{\rm{}comp}|},

and the orthogonal distance to the angular momentum vector given by

.. math::

   R_i^2 = |\vec{x}_{r,i}|^2 - \left(\vec{x}_{r,i} \frac{\vec{L}_{\rm{}comp}}{|\vec{L}_{\rm{}comp}|}\right)^2,

where the angular momentum vector and the relative position and velocity are the same as above for 
consistency.

.. _footnote-30:

**[30]** **The progenitor/descendant index** of a subhalo points to its progenitor/descendant in the SOAP catalogue of the previous/next snapshot. The progenitor index points to the subhalo that has the same HBT TrackId, and is -1 if that subhalo was not resolved in the previous snapshot. It can therefore only be used to move up the main progenitor branch, and provides no information about subhalo mergers.

The descendant index includes merger information. What happens to each subhalo between this snapshot and the next is given by ``DescendantType``, which is determined from the entry with the same TrackId in the HBT catalogue of the next snapshot:

* 0 (survives): the subhalo is still resolved. The descendant is the subhalo with the same TrackId.
* 1 (disrupts): the subhalo is no longer self-bound. The descendant is the subhalo which contains the majority of its most bound tracer particles (HBT ``DescendantTrackId``).
* 2 (sinks): the core of the subhalo overlaps in phase-space with another subhalo (HBT ``SinkTrackId != -1``). The descendant is given by HBT ``DescendantTrackId``, which agrees with ``SinkTrackId`` in almost all cases. We do not use ``SinkTrackId`` since it can point to a subhalo which itself sinks at the same snapshot.
* 3 (disrupts with no descendant): the subhalo disrupts or sinks, but the majority of its most bound tracer particles are not bound to any subhalo (HBT ``DescendantTrackId == -1``). The descendant index is -1.
* -1: the HBT catalogue for the next snapshot was not available (e.g. this is the final snapshot). The descendant index is -1.

Subhalos which disrupt and later sink in HBT ("unresolved sinking") have type 1, since only the snapshot at which the subhalo stops being resolved is considered.
