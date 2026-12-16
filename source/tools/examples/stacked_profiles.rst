:orphan:

Stacked radial profiles
=======================

This example computes the median and mean gas density profile of a sample of 10 halos with
:math:`M_{200c} \approx 10^{14} \, M_\odot` at :math:`z=0` in the L400m7 simulation.
It uses :doc:`swiftgalaxy <../swiftgalaxy>` to load the particles around each halo. The ``SWIFTGalaxies``
class chooses the order in which to loop over the halos, so that regions of the snapshot are not read more
often than necessary.

The example works as follows:

#. Select a sample of halos from the SOAP catalogue.
#. Load all the gas around each halo. By default swiftgalaxy only loads the particles which are bound to the
   subhalo, so we have to specify that we want all the particles within a region.
#. Compute a 3D profile for each halo, using radial bins in units of :math:`R_{200c}`. The value in each bin is the
   volume-weighted mean, :math:`\sum_i \rho_i V_i / \sum_i V_i`, where :math:`V_i = m_i / \rho_i` is the volume of
   each particle.
#. Combine the profiles by taking the median, mean, and 16th-84th percentiles of the halos in each radial bin.

.. code-block:: python

    import matplotlib.pyplot as plt
    import numpy as np
    import swiftsimio as sw
    from swiftgalaxy import SOAP, SWIFTGalaxies

    base_dir = "/cosma8/data/dp004/colibre/Runs"
    run = "L0400N3008/Thermal"
    snap_nr = 127  # z=0
    snapshot_filename = (
        f"{base_dir}/{run}/SOAP-HBT/colibre_with_SOAP_membership_{snap_nr:04}.hdf5"
    )
    soap_filename = f"{base_dir}/{run}/SOAP-HBT/halo_properties_{snap_nr:04}.hdf5"

    # Radial bins, in units of R200c
    radial_bins = np.logspace(-2, np.log10(3), 31)

    # ---------------------------------------------------------
    # Select a sample of halos
    # ---------------------------------------------------------
    soap = sw.load(soap_filename)
    M200c = soap.spherical_overdensity_200_crit.total_mass.to_physical_value("Msun")
    R200c = soap.spherical_overdensity_200_crit.soradius.to_comoving_value("Mpc")

    # M200c is zero for satellites, so this only selects centrals
    soap_index = np.nonzero((M200c > 10**13.9) & (M200c < 10**14.1))[0]
    # Only use the first 10 halos, to keep the example quick to run
    soap_index = soap_index[:10]
    print(f"Selected {len(soap_index)} halos")

    # ---------------------------------------------------------
    # Set up the loading of particles around each halo
    # ---------------------------------------------------------
    # By default swiftgalaxy only loads particles bound to the subhalo. To load all
    # particles we set extra_mask=None, and specify the size of the region to load.
    # The same size is used for every halo, so we base it on the largest halo.
    # The additional 0.5 R200c is because the region may not be centred exactly on
    # the halo centre.
    half_width = (radial_bins[-1] + 0.5) * np.max(R200c[soap_index])
    region = sw.cosmo_array(
        [[-half_width, half_width]] * 3,
        "Mpc",
        comoving=True,
        scale_factor=soap.metadata.a,
        scale_exponent=1,
    )
    halos = SWIFTGalaxies(
        snapshot_filename,
        SOAP(
            soap_filename,
            soap_index=soap_index,
            extra_mask=None,
            custom_spatial_offsets=region,
        ),
    )


    # ---------------------------------------------------------
    # Compute the profile of each halo
    # ---------------------------------------------------------
    def gas_density_profile(halo):
        """Volume-weighted mean gas density in each radial bin"""
        # Particle coordinates are already centred on the halo
        r = halo.gas.spherical_coordinates.r.to_physical_value("kpc")
        r200c = (
            halo.halo_catalogue.spherical_overdensity_200_crit.soradius.to_physical_value(
                "kpc"
            )
        )
        density = halo.gas.densities.to_physical_value("Msun/kpc**3")
        volume = halo.gas.masses.to_physical_value("Msun") / density

        # To compute the profile of a different property replace density in this line
        weighted_sum, _ = np.histogram(
            r / r200c, bins=radial_bins, weights=density * volume
        )
        total_volume, _ = np.histogram(r / r200c, bins=radial_bins, weights=volume)

        # Bins which do not contain any particles are set to NaN
        total_volume[total_volume == 0] = np.nan
        return weighted_sum / total_volume


    # map returns the profiles in the same order as soap_index
    profiles = np.array(halos.map(gas_density_profile))

    # ---------------------------------------------------------
    # Combine the profiles and plot
    # ---------------------------------------------------------
    median = np.nanmedian(profiles, axis=0)
    mean = np.nanmean(profiles, axis=0)
    p16, p84 = np.nanpercentile(profiles, [16, 84], axis=0)

    bin_centres = np.sqrt(radial_bins[:-1] * radial_bins[1:])

    fig, ax = plt.subplots()
    ax.fill_between(bin_centres, p16, p84, alpha=0.3, label="16th-84th percentile")
    ax.plot(bin_centres, median, label="Median")
    ax.plot(bin_centres, mean, "--", label="Mean")
    ax.set_xscale("log")
    ax.set_yscale("log")
    ax.set_xlabel(r"$r / R_{\rm 200c}$")
    ax.set_ylabel(r"$\rho_{\rm gas}$ [M$_\odot$ kpc$^{-3}$]")
    ax.legend()
    fig.savefig("stacked_profiles.png", dpi=200)

.. image:: images/stacked_profiles.png
