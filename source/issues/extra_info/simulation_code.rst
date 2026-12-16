:orphan:
:nosearch:

.. _extra_info_simulation_code:

Known issues in the simulation code
===================================

This page describes known issues in the version of the SWIFT-COLIBRE code used for
the fiducial simulations. Unless stated otherwise below, we have not been able to detect
any non-negligible differences in test runs in which these issues were fixed.

.. contents::
   :local:
   :backlinks: none

.. _simulation_code_bh:

Black hole mergers
------------------

These issues are present in both the thermal and hybrid AGN models.

Merger criterion
~~~~~~~~~~~~~~~~

Two black holes can only merge if their relative velocity is below their mutual
escape velocity. The relative velocity was in physical units, but the escape
velocity was computed using the comoving separation of the black holes instead of
the physical separation.

Velocity of the merger remnant
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The velocity of the remnant was computed by dividing the total momentum of the two
black holes by the mass of the remnant after subtracting the mass lost to
gravitational waves, instead of by the total mass before the merger.

.. _simulation_code_dust:

Dust model
----------

Dust from AGB stars
~~~~~~~~~~~~~~~~~~~

The AGB dust yields were set to zero immediately after the metals locked up in
dust had been subtracted from the gas-phase yields.

The impact is very small and limited to poorly resolved galaxies. This is because
grain evolution, particularly grain growth and its balance with elemental abundances,
strongly dominates over seeding in the ISM.

Small graphite grains in CHIMES
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The dust abundance passed to CHIMES includes a boost for small grains, to account
for their larger cross section per unit mass. This boost was not applied to small
graphite grains.

In cosmological runs this has a marginal effect on the molecular hydrogen fraction in
galaxies, owing to the weakened contribution of small graphite grains to molecule
formation. However, this does not appreciably change any of the molecular hydrogen
plots we have looked at so far, or their level of observational agreement.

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

Transfer between grain sizes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The mass transferred between large and small grains by shattering and coagulation
in a timestep was computed as :math:`m\,(e^{x} - 1)` instead of
:math:`m\,(1 - e^{-x})`, where :math:`m` is the mass in the grain size being
depleted, and :math:`x` is the timestep divided by the process timescale.
The error is therefore of order :math:`m\,x^2`, which is small given the timescales
and timesteps involved.

Coagulation timescale
~~~~~~~~~~~~~~~~~~~~~

A velocity factor in the coagulation timescale was inverted, which made the
timescale a factor of 4 longer than intended. In the bugfix runs the parameter
``DustEvolution:coagulation_timescale_norm_prefactor`` was increased by a factor of
4 to keep the calibrated timescale, so they have the same coagulation timescale as
the fiducial runs.

.. _simulation_code_hii:

HII regions
-----------

The HII region around a young star particle is rebuilt every 2 Myr. The ionising
luminosity used was the average over the interval since the previous rebuild,
instead of the average over the upcoming 2 Myr. For the first build this interval
has zero length, so the luminosity was zero and star particles had no HII region
for approximately the first 2 Myr after they formed.

.. _simulation_code_hybrid:

Hybrid AGN model
----------------

Black hole mergers
~~~~~~~~~~~~~~~~~~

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

Radiative efficiency
~~~~~~~~~~~~~~~~~~~~

* For the slim disc, the fitting formula was evaluated using the Eddington ratio
  :math:`\dot{m}` where it should have used :math:`1/\dot{m}`.
  This delays the growth of black holes that accrete at super-Eddington rates,
  although self-regulation quickly compensates.
* For the thick disc, the wrong critical Eddington ratio was used when choosing
  between the two expressions for the efficiency. The value used was the one for the
  transition between the thick and thin disc states (``mdot_crit_ADAF``).

Thermal feedback energy
~~~~~~~~~~~~~~~~~~~~~~~

The energy available for thermal feedback was the sum of the contributions from
radiation and winds in all accretion states. Only radiation should be used in the
thin disc state, and only winds in the thick and slim disc states.

Subgrid accretion disc
~~~~~~~~~~~~~~~~~~~~~~

* The warp radius of the slim disc used :math:`(H/R)^{-1}` instead of
  :math:`(H/R)^{-2}`, where :math:`H/R` is the aspect ratio of the disc.
* The angular momentum within the warp radius was a factor of 2 too large for the
  thick and slim discs.
