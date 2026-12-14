:orphan:

Host halo properties
====================

Example code for retrieving the properties of the host halo of each
galaxy, and computing the distance of each satellite from the
centre of its host.

Every subhalo in a SOAP catalogue has a ``soap.host_halo_index``, which
gives the index (within the same SOAP catalogue) of the central subhalo
of its host halo. For a central this points to itself, and for hostless
subhalos it is -1. Properties of the host can therefore be obtained by
indexing any SOAP array with ``host_halo_index``.

.. code-block:: python

    import numpy as np
    import swiftsimio as sw

    # ---------------------------------------------------------
    # Load the SOAP catalogue using swiftsimio
    # ---------------------------------------------------------
    base_dir = "/cosma8/data/dp004/colibre/Runs/"
    run = "L0100N1504/Thermal"
    snap_nr = 127  # z=0
    soap_filename = f"{base_dir}/{run}/SOAP-HBT/halo_properties_{snap_nr:04}.hdf5"
    soap = sw.load(soap_filename)

    # ---------------------------------------------------------
    # Select galaxies
    # ---------------------------------------------------------
    stellar_mass = soap.exclusive_sphere_50kpc.stellar_mass.to_physical_value("Msun")
    host_index = soap.soap.host_halo_index.value
    # Exclude hostless subhalos, which have host_halo_index == -1
    mask = (stellar_mass > 1e10) & (host_index != -1)

    is_central = soap.input_halos.is_central.value[mask] == 1
    host = host_index[mask]
    print(f"Selected {np.sum(mask)} galaxies, of which {np.sum(~is_central)} are satellites")

    # ---------------------------------------------------------
    # Get the properties of the host of each galaxy
    # ---------------------------------------------------------
    # Spherical overdensity properties are only computed for centrals,
    # so they must be read using the index of the host
    host_M200c = soap.spherical_overdensity_200_crit.total_mass.to_physical_value("Msun")[host]
    host_R200c = soap.spherical_overdensity_200_crit.soradius.to_comoving_value("Mpc")[host]

    # The FoF properties are also only stored for centrals
    host_fof_mass = soap.input_halos_fof.masses.to_physical_value("Msun")[host]

    # The halo centre is the position of the most bound particle
    centres = soap.input_halos.halo_centre.to_comoving_value("Mpc")
    galaxy_centre = centres[mask]
    host_centre = centres[host]

    # ---------------------------------------------------------
    # Compute the distance of each galaxy from the centre of its host
    # ---------------------------------------------------------
    boxsize = soap.metadata.boxsize[0].to_comoving_value("Mpc")
    offset = galaxy_centre - host_centre
    # Account for the periodic boundary conditions
    offset = (offset + boxsize / 2) % boxsize - boxsize / 2
    distance = np.sqrt(np.sum(offset**2, axis=1))

    # Satellites can lie outside R200c of their host, since FoF groups
    # are not spherical
    sat_distance = distance[~is_central] / host_R200c[~is_central]
    print(f"Fraction of satellites outside R200c: {np.mean(sat_distance > 1):.3f}")

    for i in range(5):
        print(
            f"Galaxy {i}: central={is_central[i]}, "
            f"host M200c={host_M200c[i]:.2e} Msun, "
            f"host FoF mass={host_fof_mass[i]:.2e} Msun, "
            f"distance={distance[i]:.3f} cMpc"
        )
