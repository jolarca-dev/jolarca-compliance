# RA-2026-017 - Treatment / Acceptance Plan

- Risk: RSK-017 - JolArca (marketplace, PCI-scoped) AI trio co-resident
  on the church PVE hypervisor pve-prod-hv02.
- Source (draft): jol-infrastructure issue #260 and
  docs/compliance/RA-HV02-JOLARCA-01-DRAFT.md. NOT YET SIGNED.
- Owner: JourneyOfLife (sole operator - combined CISO/Infra; no
  independent approver pre-launch).
- Status: PROPOSED - unsigned; owner must accept or reject and enter
  the expiry date before this carries effect.
- Score: Likelihood Low (2) x Impact High (5) = 10 (Medium). Agent
  estimate; owner to confirm at signature (may warrant High given a
  persistent hypervisor root-of-trust exposure exceeding RSK-016).

## Scope of what would be accepted

The JolArca AI trio (ja-rag / ja-mcp / ja-hermes) running as VMs on
pve-prod-hv02, the same hypervisor that hosts the JOL church trio
(GDPR Art. 9) and the ViaVitae / Custos-Arcae synthetic trio (#214),
over the dedicated VLAN 41 (10.41.41.0/24). Valid ONLY while the
guests hold synthetic/dev data and remain rebuildable from template.

## Compensating controls (status 2026-12-21)

- Applied: per-tenant VLAN 41 carve-out (host bridge-vids, N2048
  Gi1/0/8 + Gi1/0/48, RB5009 vlan41 + SVI); lateral inter-VLAN already
  default-dropped by the existing forward rule; per-tenant WAN-deny
  added (G-10). jol-infrastructure #260.
- Absent (block real data until complete): vmdata encryption (off,
  measured); per-tenant ZFS dataset + quota; PBS namespace
  ns/jolarca-hv02 + own escrowed key + namespace-scoped pruner +
  vzdump job (#178); strip inherited church template identity and use
  a per-tenant .sops recipient; census'd marketplace VMIDs and
  ja-prod-* naming.

## Residual risk

Shared /etc/pve root of trust across four controllers on one
consumer, unencrypted, unbacked host; PCI segmentation-validation
scope extends onto hv02 and neighbours; a single-disk/power/uplink
event is total loss. Tolerable only for idle synthetic guests within
the time-box below.

## Revert / mandatory-relocation triggers (earliest wins)

1. First real EU personal / Art. 9 / payment / KYC data on any hv02
   guest (also requires C-2/C-3/C-4 complete and a fresh acceptance).
2. Any second (non-operator) person with host access.
3. R640 (prox01) production go-live + buffer - OWNER ENTERS DATE:
   __________ .
4. Review cadence (every 2 weeks) lapsing without re-affirmation.

## Signature block (owner only)

Accepted by: JourneyOfLife  ____________________  Date: __________
Expiry date: __________
