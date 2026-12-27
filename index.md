# Frank Roarty — A Basement Lab and a Question About Empty Space

## The general story
Empty space is not quite empty. Physics has known for decades that when
two plates are brought very close together — closer than the wavelength
of light — the vacuum between them changes: some waves no longer fit,
and the plates feel a real, measured pull. That is the Casimir effect,
named for Hendrik Casimir, who predicted it in 1948.

When two parallel conductive plates approach each other they have both
capacitance and Casimir suppression. At low bias the crossover between
them sits near 100 nm — about 0.17 V across the gap. Capacitance
(C = ε₀·A / d) dominates at wider spacings or higher voltage; below
the crossover the Casimir force (F/A = π²·ħ·c / (240·d⁴)) starts to
dominate. Both include surface area A, such that substitution of
measured capacitance values can be used in Casimir derivations —
measure the capacitance, and the area cancels out of the Casimir side.

Perfect parallel plates are the static Casimir effect. But defects, or
an intentionally chaotic tapestry of geometries, form the dynamic
Casimir effect we are pursuing: to discount molecular bonding and
electron tunneling through barriers in excess of normal calculated
values — such as the tunneling described by Sonny White in 100 nm
Casimir devices, or Professor Felipe Herrera with Johan Triana,
"Enhancing Infrared-Laser Dissociation of Molecules with the
Electromagnetic Vacuum" (Phys. Rev. Lett., 7 July 2026).

I spent my working life in electronics — Navy flight deck, then
RCA/GE/Lockheed in Moorestown, sonar, gyros, Aegis. In retirement I
built a small lab in my basement to ask a question the textbooks leave
open: if the vacuum inside such a tiny gap is changed, is *time* in
there changed too?

In the twin paradox, the twin approaching c — by acceleration and an
astronomical amount of rocket fuel — is intercepting virtual
particles / vacuum wavelengths at near-c velocity. We know from the
Michelson-Morley interferometer experiments that the virtual-particle
sea has no spatial bias: virtual particles make up the isotropic sea
that, in the standard Pythagorean formula, sits at c when we are
stationary, and subtracts away from that as dilation as our velocity
increases.

So, in a poor man's time dilation — reached without spaceship or fuel —
we can use substitution to set up a flip-side relativistic environment
with no physical spatial displacement. We outside the cavity become
the relatively dilated twin, based on the Casimir nano-twin inside the
cavity, where the virtual-particle isotropic sea, traveling
orthogonally to space, dilates the nano-twin in the opposite manner
from the normal paradox. Instead of increasing the intercept rate like
the near-c spaceship, suppression of longer wavelengths makes time
inside the cavity run faster relative to us outside, still in the
isotropic sea at normal time — which is how Sonny White's tunneling
claims harvest many more orders of magnitude of electrons than
standard calculations allow.

My thesis — stated as a thesis, not established physics — is yes:
geometry slows the vacuum's isotropic rate inside the gap, time runs
faster inside relative to outside, and things that depend on rate,
like electron tunneling and the energy needed to break a hydrogen
bond, get a discount. No energy is added. Think of it as an
acceleration, not a fuel.

Companies are now claiming small currents from Casimir devices.
Plain tunneling calculations say those currents should be
impossible at their gap sizes — so either something new is
happening, or something ordinary is being misread. I am building
macro-scale versions in tantalum oxide to find out which, honestly:
leakage tests first, failed tests recorded as data, and a plain
fuse in the circuit as a witness that cannot be argued with.

A short [animation](white-vs-ours-v10.mp4) shows White's device beside
my X50/X100 cross-coupled pair.

## For Casimir insiders
- [Pocket Budget / temporal annex](https://doi.org/10.5281/zenodo.24794437)
  (Zenodo, 2026-12-03)
- [Density-Mismatch Discount of Molecular Dissociation in a Casimir
  Nanotapestry](https://doi.org/10.5281/zenodo.25662126)
  (Zenodo, 2026-12-26)
- [Animation: White's device vs. my X50/X100 cross-coupled pair](white-vs-ours-v10.mp4)
  — hosted in this repository. Magenta: tunneled electrons (grow, jump, shrink). Yellow: standing wave.

## Bench status (updated as data comes)
- X50/X100 split-cathode pair formed, graphite cathodes on, masks to clear
- No leak-free device yet — every device so far has failed the leak
  ladder, and those failures are recorded as data. That is not the same
  as "nothing there": David Fojt's work and our historical research on
  everyday capacitors both indicate residual leakage in ordinary
  commercial capacitors, which is part of what this bench is chasing
  down to a clean, attributable measurement.
- Next: capacitance certification, same-field leakage comparison,
  passive cross-connection fuse test (2.5 A). This round stays honest
  to a macro replication attempt: same static geometry, scaled up.
- After that, a colloid-masked nanotapestry seeking the dynamic
  mirror effect — that is our own detour into what we think is
  going on, not a replication of White's device.

## Contact
froarty57@gmail.com
