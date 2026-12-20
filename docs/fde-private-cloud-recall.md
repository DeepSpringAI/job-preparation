# FDE Interview Recall — Private Cloud Deployment

Companion to the [conceptual mind map](fde-interview-mind-map.md).

Scenario: a private equity firm wants an investment research assistant deployed within its controlled cloud environment. A private deployment does not necessarily require self-hosting the LLM; approved managed model services with private connectivity may be suitable, subject to data-handling and contractual requirements. Private networking alone is not a guarantee of data residency or retention policy compliance.

```mermaid
mindmap
  root((Private Cloud))
    Networking
    IAM
    Encryption
    IaC
    CI/CD
    DR and Patching
```

## 1. Networking — Who can connect to what?

A VPC or VNet is a logically isolated cloud network. Use network segmentation, private endpoints, controlled inbound and outbound connections, and egress policies to restrict communication. The research application and storage can reside in the controlled customer network, with a managed model accessible through an approved private endpoint where supported. Private connectivity does not by itself establish authorization or data residency.

Memory trigger: **Control the communication pathways.**

## 2. IAM (Identity and Access Management) — Who can do what?

Manage human and software identities. An analyst can read authorized records; a retrieval service can query only the authorized data; a deployment identity can deploy approved application versions. Use narrowly scoped permissions, managed service identities and short-lived credentials where feasible rather than permanent shared administrator credentials. IAM supports least privilege, but document-level permissions and user-authorized task scope still require application-level enforcement.

Memory trigger: **Make every identity's permissions explicit.**

## 3. Encryption — Protect information at rest and in transit

Encrypt stored documents, vector databases, backups and other sensitive artifacts. Protect network communications with TLS. Establish key ownership, permitted usage, rotation and recovery. Customer-managed keys may be a requirement. Encryption complements authorization, not replaces it; authorized services can still decrypt content.

Memory trigger: **Protect stored and transmitted data.**

## 4. IaC (Infrastructure as Code) — Define the environment reproducibly

Describe network, compute, databases, IAM policies and monitoring resources in version-controlled infrastructure definitions (for example, Terraform, CloudFormation or Bicep), rather than manually configuring each resource. Review infrastructure change plans, enforce environment policies, and use secure secret management. Differences between development, staging and production should be explicit. IaC makes infrastructure reproducible and auditable; it does not automatically ensure all configuration is appropriate or that sensitive state is safe.

Memory trigger: **Build the environment from version-controlled definitions.**

## 5. CI/CD (Continuous Integration / Continuous Delivery or Deployment) — Release changes safely

Continuous integration integrates and tests changes frequently: unit, retrieval, generation, security and regression evaluations. Continuous delivery produces validated, releasable artifacts; continuous deployment may automatically release qualifying changes, if permitted. In a customer-controlled environment, approvals and security gates may be mandatory. Promote immutable versioned artifacts through staging, optional shadow and canary tests, and production. Monitor thresholds and retain a tested rollback or forward-recovery plan. Ensure shadow runs cannot produce production side effects.

Memory trigger: **Test, approve, and release repeatably.**

## 6. DR and Patching — Recover and maintain the system

Disaster recovery (DR) is the plan for restoring data and services after major failures. RPO is the maximum tolerable data loss measured in time; RTO is the target time to restore service. Use tested backups, recovery procedures and appropriate redundancy. Patching is applying security and reliability updates to operating systems, dependencies, containers, runtime services, and other components for which the deployment owner is responsible. Test updates, deploy in controlled phases, and verify recovery readiness. Responsibility varies by managed service, self-hosted infrastructure, contract and provider.

Memory trigger: **Recover when things break; maintain them so they are less likely to break.**

## Four architectural categories

| Category | Key concepts |
|---|---|
| Security | Networking, IAM, encryption, data residency and egress |
| Infrastructure | Compute, containers, storage, managed or self-hosted inference, IaC |
| Deployment | CI/CD, versioned artifacts, approval and regression gates, rollback |
| Operations | Monitoring, scaling, disaster recovery, patching and shared responsibility |

## Interview takeaway

A private deployment changes the trust boundary, infrastructure ownership, deployment process and operational responsibilities. Clarify the customer's actual requirements rather than assuming self-hosting or Kubernetes is mandatory. Agree on who provisions infrastructure, operates services, monitors and patches systems, handles backups and incident response, and pays for compute. Balance control, operational effort, cost and reliability.
