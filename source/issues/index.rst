Known issues
============

This page tracks known issues related to the simulation and data products.
It will be updated as new issues are discovered.
The issues are grouped into the sections below. Each section begins with a list
of the issues it contains.

.. rst-class:: issues-contents

* :ref:`issues_simulation_general` - Limitations of the model and problems that occurred for individual runs.
* :ref:`issues_simulation_code` - Issues in the version of SWIFT used for the simulations.
* :ref:`issues_snapshots` - Missing, incorrect or limited particle properties in the snapshots.
* :ref:`issues_fof` - Incorrect FoF group catalogues for some snapshots.
* :ref:`issues_hbt` - Code version differences in the HBT catalogues for some runs.
* :ref:`issues_soap` - Incorrect or missing properties in some of the SOAP catalogues.

.. _issues_simulation_general:

Simulation (general)
--------------------

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_bh_satellites:

Black holes in satellite galaxies
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For computational efficiency reasons, black hole particles are only repositioned (i.e. moved by hand down the potential gradient to compensate for unresolved dynamical friction) onto gas particles. For gas-poor galaxies, such as low-mass satellites, this can have the consequence that black holes leave their host galaxy, either temporarily or permanently. Care should therefore be taken when studying black holes and/or AGN feedback in satellite galaxies (see :ref:`extra_info_bh_occupation_fraction`). To help correct for lost black holes, we provide catalogues of the peak mass of the most massive black hole along each subhalo's main progenitor branch (see :ref:`soap_history`).

.. _issues_agn_heating:

Particles recently heated by feedback
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

AGN and SN feedback is implemented by heating/kicking particles to very high temperatures/velocities,
which is necessary to overcome numerical overcooling. Because the gas particles subject
to energy injection by feedback are selected from the
SPH neighbours of black holes/young stars, they tend to be
part of the dense interstellar medium. This implies that for
a few time steps following energy injection, i.e. until the
particles have responded hydrodynamically to the energy
injection, such dense and hot gas can artificially distort the
observational properties of galaxies, such as their X-ray
emission. We therefore advise to test the effect of excluding recently heated/kicked particles, which can be done
using the particle property tracking the last time a particle was injected with feedback energy.
Note, however, that particles near recently heated particles
may also temporarily become very hot.
We therefore advise to also explore the effect of excluding
all gas with ISM-like densities.

.. _issues_spurious_bh_seeding:

Spurious black hole seeding
~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the L200m6 simulation a single friends-of-friends black hole seeding pass
at :math:`a = 0.820801` (:math:`z \approx 0.218`) produced roughly
780,000 black holes in one step, about 45 times more than a normal seeding
pass at this redshift (typically 16,000-17,000).

These particles first appear in snapshot 114
and can be identified with ``FormationScaleFactors == 0.82080078125``.
At snapshot 114 about 77% of them are not in any FoF group
(``FOFGroupIDs == 2147483647``), with the remaining 23% assigned to a FoF group.
99% of these spurious black holes persist to :math:`z = 0`,
but the majority remain at their seed mass and do not grow
through accretion or mergers.
As a result global black hole scaling relations for this run
(e.g. the black hole mass - stellar mass relation) are unaffected.

Run restarted from snapshot
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The L200m6 DMO run experienced a disk failure at :math:`z \approx 0.22` and was
restarted from the most recent snapshot. This restart introduced minor
discontinuities in the time integration of some particle trajectories.
To quantify the effect of the restart, the L100m6 DMO run was restarted from the same
snapshot and compared with the uninterrupted run, with negligible differences
found between the two.

.. _issues_simulation_code:

Simulation (code)
-----------------

These are bugs in the version of the SWIFT-COLIBRE code used for the
simulations. Unless stated otherwise, we have not been able to detect any
non-negligible differences in test runs in which these issues were fixed.
Even where the differences are not negligible for a particular observable, we have
found them to be very small.
These test runs are available as :ref:`variation runs <variation_bugfix_runs>`.

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_code_bh_merger_criterion:

BH merger criterion
~~~~~~~~~~~~~~~~~~~

Two black holes can only merge if their relative velocity is below their mutual
escape velocity. The relative velocity was in physical units, but the escape
velocity was computed using the comoving separation of the black holes instead of
the physical separation.

.. _issues_code_bh_merger_velocity:

Velocity of remnant after a BH merger
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The velocity of the remnant was computed by dividing the total momentum of the two
black holes by the mass of the remnant after subtracting the mass lost to
gravitational waves, instead of by the total mass before the merger.

.. _issues_code_agb_dust:

Dust yield from AGB stars
~~~~~~~~~~~~~~~~~~~~~~~~~

The AGB dust yields were set to zero immediately after the metals locked up in
dust had been subtracted from the gas-phase yields.

The impact is very small and limited to poorly resolved galaxies. This is because
grain evolution, particularly grain growth and its balance with elemental abundances,
strongly dominates over seeding in the ISM.

.. _issues_code_graphite_chimes:

Treatment of small graphite dust grains in CHIMES
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The dust abundance passed to CHIMES includes a boost for small grains, to account
for their larger cross section per unit mass. This boost was not applied to small
graphite grains.

In cosmological runs this has a marginal effect on the molecular hydrogen fraction in
galaxies, owing to the weakened contribution of small graphite grains to molecule
formation. However, this does not appreciably change any of the molecular hydrogen
plots we have looked at so far, or their level of observational agreement.

.. _issues_code_ccsn_dust:

Dust from core-collapse supernovae
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dust from supernovae should be seeded with 90% of the mass in large grains and 10%
in small grains. For silicates these fractions were applied repeatedly, as the code
looped over the elements which make up the grain, instead of once. Small silicate
grains were therefore seeded with about 0.1% of the silicate dust mass instead of
10%. Graphite contains a single element, and so was not affected.

The yield calculation also used an atomic number fraction instead of a mass
fraction. As a result, the ratio of magnesium to iron silicates is approximately 16%
higher than expected. This error only affects the yields from core-collapse
supernovae, not the evolution of grains in the ISM.

.. _issues_code_grain_transfer:

Mass transfer between dust grain sizes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The mass transferred between large and small grains by shattering and coagulation
in a timestep was computed as :math:`m\,(e^{x} - 1)` instead of
:math:`m\,(1 - e^{-x})`, where :math:`m` is the mass in the grain size being
depleted, and :math:`x` is the timestep divided by the process timescale.
The error is therefore of order :math:`m\,x^2`, which is small given the timescales
and timesteps involved.

.. _issues_code_coagulation_timescale:

Dust coagulation timescale
~~~~~~~~~~~~~~~~~~~~~~~~~~

A velocity factor in the coagulation timescale was inverted, which made the
timescale a factor of 4 longer than intended. In the bugfix runs the parameter
``DustEvolution:coagulation_timescale_norm_prefactor`` was increased by a factor of
4 to keep the calibrated timescale, so they have the same coagulation timescale as
the fiducial runs.

.. _issues_code_hii_luminosity:

Ionising luminosity for HII regions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The HII region around a young star particle is rebuilt every 2 Myr. The ionising
luminosity used was the average over the interval since the previous rebuild,
instead of the average over the upcoming 2 Myr. For the first build this interval
has zero length, so the luminosity was zero and star particles had no HII region
for approximately the first 2 Myr after they formed.

.. _issues_code_hybrid_bh_mergers:

Black hole mergers in hybrid AGN runs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* When computing the spin of the remnant, the term for the orbital angular momentum
  :math:`\boldsymbol{\ell}` was multiplied by the spin of the secondary instead of
  being added to it. For a mass ratio :math:`q` the numerator should be
  :math:`\boldsymbol{a}_1 + q^2 \boldsymbol{a}_2 + q\,\boldsymbol{\ell}`, but was
  :math:`\boldsymbol{a}_1 + q^2 \boldsymbol{a}_2 \, q\,\boldsymbol{\ell}`
  (evaluated separately for each component).
  This has a minor effect only for black holes that grow predominantly through
  mergers, and is negligible otherwise.
* When computing the mass lost to gravitational waves, the effective spin was
  normalised by :math:`(1 + q^2)^2` instead of :math:`(1 + q)^2`.

.. _issues_code_hybrid_efficiency:

Radiative efficiency in hybrid AGN runs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* For the slim disc, the fitting formula was evaluated using the Eddington ratio
  :math:`\dot{m}` where it should have used :math:`1/\dot{m}`.
  This delays the growth of black holes that accrete at super-Eddington rates,
  although self-regulation quickly compensates.
* For the thick disc, the wrong critical Eddington ratio was used when choosing
  between the two expressions for the efficiency. The value used was the one for the
  transition between the thick and thin disc states (``mdot_crit_ADAF``).

.. _issues_code_hybrid_thermal_energy:

Thermal feedback energy in hybrid AGN runs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The energy available for thermal feedback was the sum of the contributions from
radiation and winds in all accretion states. Only radiation should be used in the
thin disc state, and only winds in the thick and slim disc states.

.. _issues_code_hybrid_accretion_disc:

Subgrid accretion disc in hybrid AGN runs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* The warp radius of the slim disc used :math:`(H/R)^{-1}` instead of
  :math:`(H/R)^{-2}`, where :math:`H/R` is the aspect ratio of the disc.
* The angular momentum within the warp radius was a factor of 2 too large for the
  thick and slim discs.

.. _issues_snapshots:

Snapshots
---------

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_z0_averaged:

No z=0 time averaged quantities
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Time averaged quantities (SFRs and BH accretion rates) are missing for the z=0 snapshot.

Runs affected:

* ``L0100N0752/Thermal``
* ``L0100N0752/Hybrid``
* ``L0200N1504/Thermal``
* ``L0200N1504/Hybrid``
* ``L0050N0752/Hybrid``


.. Also the old variation runs?

.. _issues_overflow_progenitor_id:

Overflow in progenitor IDs
~~~~~~~~~~~~~~~~~~~~~~~~~~

For some runs the field ``ProgenitorParticleIDs`` was initialised with values that overflowed for some particles.

Runs affected:

* ``L0100N0752/Thermal``
* ``L0100N0752/Hybrid``
* ``L0200N1504/Thermal``
* ``L0050N0752/Thermal``
* ``L0050N0752/Hybrid``
* ``L0100N1504/Thermal``

.. Also the old variation runs?

.. _issues_star_split_data:

Missing splitting information for star particles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When a gas particle was converted into a star particle the particle splitting
information was not copied over. Therefore ``ProgenitorParticleIDs``,
``SplitCounts`` and ``SplitTrees`` are zero for all star particles that formed
during the simulation.

.. _issues_untrackable_splits:

Untrackable particle splits
~~~~~~~~~~~~~~~~~~~~~~~~~~~

For some runs the information that is used to track particle splits
could only accommodate up to 64 splits.
This limit was due to the format of the ``SplitTrees`` dataset.
A very small number of particles in these runs have > 64 splits.

Runs affected:

* ``L0050N0752/Thermal``
* ``L0050N0752/Hybrid``
* ``L0100N1504/Thermal``

The updated version of the code can correctly track 255 particle splits,
as the ``SplitCounts`` dataset has datatype ``uint8``.
The following runs have a small number of particles with > 255 splits:

* ``L0050N1504/Thermal``

.. Also the old variation runs?

.. _issues_kicked_particles_tracer:

Kicked particles tracer
~~~~~~~~~~~~~~~~~~~~~~~

The jet-related tracer recording BH IDs that kicked particles
had a maximum value of 127.

Runs affected:

* ``L0100N0752/Hybrid``
* ``L0200N1504/Hybrid``
* ``L0050N0752/Hybrid``

.. Also the old variation runs?

.. _issues_z0_negative:

Negative time averaged quantities
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The time averaged SFRs and BH accretion rates can be negative for a small number of particles.
This was due to a bug in how the averaging variable was initialised for timesteps straddling the start of the recording window.
If such a particle was hit by feedback before its timestep ends,
a correction term was left uncompensated, which produces a negative value in the snapshot.
Any negative values should be set to zero.

.. _issues_averaged_window:

Averaging window for closely spaced snapshots
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The time averaged SFRs and BH accretion rates are normally averaged over the
100 Myr (index 0) and 10 Myr (index 1) windows preceding each snapshot.
If the time between two consecutive snapshots is shorter than one of these windows,
the averaging window is instead set equal to that shorter interval.
Note this is not a bug. The accumulated quantity is normalised over the actual window
used, so the output is still a correctly averaged rate. For example, if two
snapshots are only 25 Myr apart, the value stored in index 0 is a rate averaged
over 25 Myr rather than 100 Myr.

.. _issues_averaged_split:

Quantities not divided between split particles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When a gas particle is split during the averaging window, the accumulated
SFR is not divided between the two resulting particles. Both particles therefore
inherit the full value accumulated by the parent before the split, and summing
``AveragedStarFormationRates`` over particles double counts the contribution of
the parent prior to the split.
Similarly, ``EnergiesReceivedFromJetFeedback`` is not divided when a gas particle
is split, so both resulting particles inherit the full value of the parent.

.. _issues_hii_regions:

HII region flag
~~~~~~~~~~~~~~~

Gas particles have a property called ``HIIregionsEndTime``.
This value can be useful since if it is not equal to -1 then the particle
is currently deemed to be in an HII region.
Note however that some particles with ``HIIregionsEndTime != -1``
will have recently been hit by feedback,
and these should probably not be counted as HII regions (depending on your analysis).

This property was originally not enabled to be output, and so is completely missing
from certain runs, and is only available for low redshift outputs of other runs.
However, selecting particles with ``HI/H == 0`` and ``density/m_h > 10**-5``
will return the particles that are in HII regions (see :ref:`extra_info_hii_regions`).

.. _issues_fof:

FoF
---

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_fof_group_ids:

Incorrect FoF catalogues
~~~~~~~~~~~~~~~~~~~~~~~~

For some snapshots the FoF catalogues in the ``fof`` directory are incorrect,
due to a bug in SWIFT when combining the particles of each FoF group to
compute the group properties. The FoF group of each particle
(``FOFGroupIDs`` in the snapshots) is correct. Corrected catalogues are available in the ``fof_radii`` directory, which also
contains the radius of each FoF group. The ``fof_radii`` catalogues are available
for all snapshots, and so should always be used instead of the catalogues in the
``fof`` directory. Snapshots affected:

* ``L0200N3008/Thermal``: snapshots 105-127
* ``L0400N3008/Thermal``: snapshots 119-127

In general there is no need to use the FoF catalogues directly, as the
properties of the host FoF group of each subhalo are also available in the
SOAP catalogues (see :doc:`this example <../tools/examples/host_properties>`).

.. _issues_hbt:

HBT-HERONS
----------

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_hbt_high_cadence:

High cadence runs
~~~~~~~~~~~~~~~~~

The HBT catalogues for the high cadence runs were created using an older version
of the HBT code. This is because we needed to delete the snapshots of the runs as
they progressed due to the large data volume, which prevented us from rerunning the
new version of HBT-HERONS. This has the following minor effects:

* In HBT-HERONS we allow gas particles to be "reattached" to
  satellites, which allows for gas accretion onto satellite subhalos that otherwise
  would not occur. Some of this accreted gas does form stars within the satellites,
  and so without the reattachment step the stars are assigned to the central subhalo
  instead of the satellites. The high cadence runs do not have gas reattachment.
* In the high-cadence HBT-HERONS catalogues, a bug caused :math:`H(z)/h` to be
  used as the Hubble parameter instead of :math:`H(z)`. This affects the
  snapshots at which HBT restarted.
  The masses in the catalogues are always stored in units of :math:`10^{10}\,M_\odot`,
  so that value should be used directly instead of reading ``Cosmology/HubbleParam``
  to determine the mass units.

.. _issues_hbt_soap_index:

Missing SOAPIndex
~~~~~~~~~~~~~~~~~

The ``Subhalos/SOAPIndex`` dataset, which gives the index of each subhalo in the
corresponding SOAP catalogue, was added to the sorted HBT-HERONS catalogues after
most of the runs had been processed. It is therefore missing from most of the sorted
catalogues. In these cases the catalogues can be linked using ``TrackId``, which is
stored in the SOAP catalogues as ``soap.input_halos_hbtplus.track_id``.

.. _issues_soap:

SOAP
----

.. contents::
   :local:
   :backlinks: none
   :class: issues-contents

.. _issues_flow_rate_pseudo_evolution:

Incorrect pseudo-evolution correction for flow rate
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:ref:`The flow rates <footnote-7>` include a correction for the
pseudo-evolution of the SO radius. In older SOAP catalogues the :math:`z=0`
values of the density parameters were used when computing this correction
for all redshifts. The correction also assumed the ``200_crit`` definition,
so the flow rates for the other SO definitions (``200_mean`` and ``BN98``)
are incorrect.
Catalogues with the updated correction can be identified by checking the
description of the flow rate properties. The updated version ends with
"Pseudo-evolution correction applied to every SO radius."

.. _issues_hi_h2_weighted_oxygen:

Incorrect particle selection for HI and H2 weighted abundances
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SOAP properties
``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfAtomicGas{Low,High}Limit``
and ``LogarithmicMassWeightedDiffuseOxygenOverHydrogenOfMolecularGas{Low,High}Limit``
should weight the
O/H ratio of each gas particle by its HI or H2 mass, and normalise by the
total HI or H2 mass of the gas in the aperture. In older SOAP catalogues the
weighted sum mistakenly only included cold dense gas particles, rather than all
the gas in the aperture.
Catalogues with the updated values can be identified by checking the
description of these properties. The updated version reads "Logarithmic sum of
the diffuse oxygen over hydrogen ratio of gas, weighted by the atomic hydrogen
mass." (or "molecular hydrogen mass" for the H2 weighted properties).

Missing hybrid AGN feedback quantities
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SOAP catalogues for runs with hybrid AGN feedback
:ref:`have some additional properties <soap_hybrid_properties>` not present in
the thermal AGN runs. However, some hybrid SOAPs were run using
the wrong parameter file, and so are missing the additional properties. These
will be added in the future. Runs affected:

* ``L0100N1504/Hybrid``: snapshots 110-118, 120-122, 124

Missing descendant track id
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SOAP catalogues contain the property ``soap.descendant_index`` which gives
the index for the descendant of each subhalo. For some SOAP catalogues these
values are missing. They are available in the additional
:ref:`SOAP-DescendantInfo catalogues <soap_descendant_info>`.

.. _issues_descendant_merger_info:

Descendant index only follows the main branch
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In old SOAP catalogues ``soap.descendant_index`` only points to the
subhalo with the same ``TrackId`` in the next snapshot, and is -1 if that
subhalo is not resolved in the next snapshot (e.g. because it has merged).
The property ``soap.descendant_type`` is missing. Newer versions of SOAP set
``soap.descendant_index`` to the subhalo which a subhalo merges with, and
``soap.descendant_type`` indicates whether the subhalo survives, disrupts, or
sinks (see :ref:`footnote 30 <footnote-30>`). These values are available for
the existing catalogues in the additional
:ref:`SOAP-DescendantInfo catalogues <soap_descendant_info>`.

.. _issues_progenitor_descendant_index_order:

Incorrect progenitor and descendant indices for some snapshots
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To compute ``soap.progenitor_index`` and ``soap.descendant_index``, SOAP
reconstructs the order of the subhalos in the SOAP catalogue of the
previous/next snapshot. Due to a bug in this reconstruction, subhalos lying
exactly on the boundary of a SWIFT cell could be placed in the wrong cell,
which shifts the position of the other subhalos in that cell. This means that
for a small number of snapshots the progenitor and descendant indices which
point into that snapshot are incorrect for some subhalos. For example, in
``L0025N0752/Thermal`` the descendant indices of a few thousand subhalos
in snapshot 102 and the progenitor indices of a few thousand subhalos in
snapshot 104 are incorrect. Indices which are -1 are not affected.
Corrected values of both indices are available in the
additional :ref:`SOAP-DescendantInfo catalogues <soap_descendant_info>`.
Alternatively, the ``TrackId`` can be used to match subhalos between snapshots.

.. _issues_averaged_sfr_stars:

Averaged star formation rates missing star particle contribution
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SOAP property ``AveragedStarFormationRate`` was originally computed by summing
the ``AveragedStarFormationRates`` of the gas particles only. This misses the
star formation of gas particles that were converted into stars during the averaging
window. In newer SOAP catalogues the ``AveragedStarFormationRates`` of the star
particles, which store the value accumulated before the particle became a star,
are also included.
Catalogues with the updated values can be identified by checking the
description of ``AveragedStarFormationRate``. The updated version ends with
"Includes the contribution of gas particles that were converted to stars during
the averaging window."
The size of this effect is shown in :ref:`extra_info_avg_sfr_stars`.

.. _issues_so_spin_parameter:

Spin parameter normalisation for spherical overdensities
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The SOAP property ``SpinParameter`` follows the definition of
:ref:`Bullock et al. (2001) <footnote-10>`, which normalises the angular momentum
by the circular velocity at the halo radius, :math:`v_{\rm{}circ}(R) = \sqrt{GM/R}`.
In older SOAP catalogues the spherical overdensity values were instead normalised by
the maximum circular velocity, :math:`v_{\rm{}max}`, which is reached well inside
the SO radius. This biases the spin parameter of SO apertures low by a factor
:math:`v_{\rm{}circ}(R_{\rm{}SO}) / v_{\rm{}max}`, which depends on the halo
concentration. The values for bound subhalos are unaffected, since there the
radius used is the one at which :math:`v_{\rm{}max}` is reached.
Catalogues with the updated values can be identified by checking the
description of ``SpinParameter``. The updated version reads "Bullock et al. (2001)
spin parameter, normalised by the circular velocity at the halo radius."
Values from older catalogues can be corrected by rescaling as

.. math::

   \lambda{}_{\rm{}new} = \lambda{}_{\rm{}old} \, \frac{v_{\rm{}max}}{\sqrt{G M_{\rm{}SO} / R_{\rm{}SO}}},

where :math:`v_{\rm{}max}`, :math:`M_{\rm{}SO}` and :math:`R_{\rm{}SO}` are the
``MaximumCircularVelocity``, ``TotalMass`` and ``SORadius`` of the same SO aperture.

Missing energies for DMO runs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The properties ``soap.bound_subhalo.kinetic_energy_total`` and
``soap.bound_subhalo.potential_energy_total`` were originally only computed
for the hydrodynamical runs. They are therefore missing from the SOAP
catalogues of most DMO runs. These will be added in the future.

.. _issues_overflow_snapshotindexoflastisolation:

Overflow in SnapshotIndexOfLastIsolation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The field ``soap.input_halos_hbtplus.snapshot_of_last_isolation`` gives the
latest snapshot when this subhalo was a central. It should be -1 if the subhalo
has always been a central. However, the array was set to have an unsigned integer
datatype, meaning that it could only contain non-negative values. When the value
should have been -1 it wrapped around and was set as 18446744073709551615 instead
(:math:`2^{64} - 1`, the maximum possible value for unsigned int64).
