# RA-2026-016 - Treatment / Acceptance Plan

- Risk: RSK-016 - Multi-controller dev workloads co-resident on the
  sole-owner operator workstation.
- Source acceptance: jol-infrastructure issue #185 (signed 2026-12-13).
- Owner: JourneyOfLife (sole operator - combined CISO/Infra; no
  independent approver pre-launch).
- Status: Accepted (dev/test scope only) - review 2027-03-13.
- Score: Likelihood Low (2) x Impact High (4) = 8 (Medium).

## Scope of what is accepted

Docker containers for three unaffiliated controllers (jolarca-dev,
journeyoflife-dev, viavitae-dev) run on the operator workstation
(192.168.88.249, Docker 29.10.1) sharing one root of trust, with no
inter-controller VLAN/L2 segregation. Valid only while the volumes hold
dev/test data.

## Measured compensating controls (2026-12-13, read-only)

- All DB/cache containers publish to 127.0.0.1 only (loopback); nothing
  bound to 192.168.88.0/24. No lateral/DB reachability from the LAN.
- Per-compose-project bridge networks (not one flat bridge).
- DB introspection (metadata-only, no row reads): the three DBs are
  effectively empty (only PostGIS spatial_ref_sys=0; 7.5-16 MB) - no
  real personal, payment, or KYC data present.

## Residual risk accepted

Shared root of trust across controllers; PCI/GDPR scope would expand if
the host ever holds real data. Accepted because dev/test-only plus
strong network isolation.

## Revert / mandatory-relocation triggers (earliest wins)

1. First real EU personal / special-category (Art. 9) data, or any
   payment card / KYC data, enters any volume on this host.
2. Any non-operator person or second developer gains host access.
3. 2027-03-13 - hard 90-day expiry; re-affirm or relocate.

## Relocation target (on trigger)

Move the affected tenant stack to its ratified placement - marketplace
on prox01 (R640: ECC / iDRAC / PLP) or hv03 VLAN-50 - with per-tenant
ZFS pools, per-tenant sops recipient set, PBS namespace plus own key,
and the enterprise-hardware revert clause.

## Governance-home note

This register row is the JolArca-side mirror; the operational change
record lives in jol-infrastructure (issue #185 + CHANGELOG). Cross-plane
write kept to the acceptance record only (AGENTS.md 0.2 tree separation
respected).
