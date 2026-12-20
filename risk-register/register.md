# Risk Register

Reviewed at every gate and quarterly. See `README.md` for scoring model.

## Active Risks

| ID | Category | Description | Likelihood | Impact | Score | Mitigation | Owner | Status |
|----|----------|-------------|-----------|--------|-------|------------|-------|--------|
| RSK-001 | Security | Payment data breach (Stripe token leak) | Low | Very High | High | SAQ-A scope; no PAN stored; Vault secrets; Gitleaks CI | CISO | Active |
| RSK-002 | Security | Vault unseal key compromise | Very Low | Critical | Critical | Split custody (3-of-5); offline storage; no electronic copies | CISO | Active |
| RSK-003 | Compliance | GDPR fine — Art. 9 religious data | Medium | High | High | pgcrypto FLE; no profiling; DPIA-002/003 reviewed | DPO | Active |
| RSK-004 | Compliance | VAT OSS non-compliance | Low | High | High | OSS registration initiated; automated quarterly returns | Finance | Active |
| RSK-005 | Availability | Single Proxmox host failure | Low | Very High | High | Daily backups; offsite copy; restore drill tested quarterly | Infra | Active |
| RSK-006 | Security | WireGuard mesh failure | Low | High | High | Monitoring alerts; incident runbook; <15min detection | Infra | Active |
| RSK-007 | Compliance | DSA Art. 30 — seller KYC incomplete | Medium | Medium | Medium | KYC-lite process; VIES live validation; annual review | Legal | Active |
| RSK-008 | Security | Supply chain attack (dependency) | Medium | High | High | pip-audit + npm audit CI; Dependabot; lockfile hashes | Infra | Active |
| RSK-009 | Availability | VIES gateway downtime | Medium | Low | Low | Format-only fallback; manual review flag; 24h cache | Backend | Active |
| RSK-010 | Compliance | i.SAF filing late | Low | Medium | Medium | Monthly automated export; calendar reminders | Finance | Active |
| RSK-011 | Security | LLM provider data leak (PII in prompts) | Medium | High | High | PII guardrail (fail-closed); no content stored; self-hosted preferred | AI Team | Active |
| RSK-012 | Availability | Backup failure (BorgBackup) | Low | High | High | Staleness alert (25h); weekly restore drill; offsite copy | Infra | Active |
| RSK-013 | Compliance | Cross-border data transfer (OpenAI/Anthropic) | Medium | Medium | Medium | SCCs + TIA; EU provider preferred; PII filtered before egress | DPO | Active |
| RSK-014 | Security | Refund PSP-execution gap: internal refund endpoint is gated through the payment boundary (422 reason-mandatory, refundable-status, over-refund prevention - routing PROVEN) but PSP-side money movement is not yet wired; launch-gating for the first real refund. | Medium | High | 12 (High, reconciled estimate - confirm at next gate) | Routing controls hold; remaining = PSP refund execution wiring + evidence, due at live PSP integration. See audits/gate-evidence/G3-payments (STEP22C, G3_DECISION). | Marketplace (eng) | Open - due at live PSP wiring |
| RSK-015 | Compliance | Missed or late recurring statutory filing - obligations surface only when the penalty arrives (general class above RSK-010 i.SAF). | Medium | Medium | 6 (Medium, reconciled estimate - confirm at next gate) | Calendar of obligations (OBL register) + automated monthly exports + quarterly review reminders; see STEP26_CORRECTIONS.md. | Finance | Active |
| RSK-016 | Compliance | Multi-controller dev workloads (JOL / JolArca / ViaVitae) co-resident as Docker containers on the sole-owner operator workstation; shared root of trust, no inter-controller L2/VLAN segregation. Dev/test data only. | Low | High | 8 (Medium) | Loopback-only port publish (127.0.0.1) + per-tenant compose bridge networks, nothing bound to the LAN. Accepted dev/test-only; revert on first real personal / payment / KYC data, any second person, or 2027-03-13; relocate to prox01 / hv03 VLAN-50 per-tenant. | JourneyOfLife (operator, sole CISO/Infra) | Accepted (review 2027-03-13) |
| RSK-017 | Compliance | JolArca (marketplace, PCI-scoped) AI trio (ja-rag / ja-mcp / ja-hermes) proposed co-resident on the church PVE hypervisor pve-prod-hv02, alongside the JOL church trio (GDPR Art. 9) and the ViaVitae / Custos-Arcae synthetic trio; shared /etc/pve root of trust, single unencrypted vmdata, no PBS backup job today. Synthetic/dev data only. VLAN-41 carve-out applied (jol-infrastructure #260). | Low | High | 10 (Medium) | Per-tenant VLAN 41 isolation + RB5009 default-drop inter-VLAN + per-tenant WAN-deny (G-10) already applied. Mandatory before ANY real data: vmdata encryption, ns/jolarca-hv02 + own escrowed key + vzdump job (#178), strip inherited church template identity + per-tenant .sops recipient, ja-prod-* naming + marketplace VMID block. Revert on first real / payment / Art. 9 data or at R640 (prox01) go-live. | JourneyOfLife (operator, sole CISO/Infra) | Proposed - unsigned; owner to accept/reject and set expiry (agent mirror of jol-infrastructure #260 / RA-HV02-JOLARCA-01-DRAFT) |

## Risk Scoring Model

- **Likelihood**: Very Low (1) / Low (2) / Medium (3) / High (4) / Very High (5)
- **Impact**: Low (1) / Medium (2) / High (3) / Very High (4) / Critical (5)
- **Score**: Likelihood × Impact —
  Low (1-4) / Medium (5-9) / High (10-16) / Critical (17-25)

## Review History

| Date | Reviewer | Changes |
|------|----------|---------|
| 2026-09-02 | Compliance Team | Initial register populated (13 risks) |
| 2026-12-13 | JourneyOfLife (agent, op-authorized) | Added RSK-016 (workstation multi-controller dev co-residency) mirroring jol-infrastructure#185 acceptance; treatment plan RA-2026-016 |
| 2026-12-13 | JourneyOfLife (agent, op-authorized) | Reconciled register-vs-audit drift: added RSK-014/RSK-015 rows (previously only in CHANGELOG/STEP26/G3 audits); severities are reconciled estimates pending owner confirmation |
| 2026-12-21 | JourneyOfLife (agent, op-authorized) | Added RSK-017 (JolArca AI trio co-resident on church hypervisor hv02) mirroring jol-infrastructure #260 / RA-HV02-JOLARCA-01-DRAFT; treatment plan RA-2026-017; PROPOSED - owner signature + expiry pending |
