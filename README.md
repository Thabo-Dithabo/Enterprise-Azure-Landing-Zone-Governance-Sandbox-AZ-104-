# Enterprise-Azure-Landing-Zone-Governance-Sandbox-AZ-104-
Manage Azure identities and governance
Enterprise Azure Landing Zone & Governance Sandbox (AZ-104)




Executive Summary

In multi-department cloud environments, unmanaged access, inconsistent resource tagging, and lack of spending guardrails lead to security exposure and unexpected cloud bills.
This project implements a zero-trust, policy-driven Azure Landing Zone for a simulated mid-sized enterprise with segregated IT and Finance business units. It demonstrates end-to-end administration of Microsoft Entra ID, Role-Based Access Control (RBAC), Azure Policy, Resource Locks, and FinOps Cost Management—engineered with a $0 operational footprint.

1. Architecture & Governance Hierarchy

The environment follows the Microsoft Cloud Adoption Framework (CAF) best practices by separating management scopes from the Tenant Root Group, enforcing least-privilege access, and applying automated guardrails at scale.
Show Code
Download diagram SVG




2. Identity & Access Automation Flow (Microsoft Entra ID)

Rather than assigning licenses and permissions manually per user—which creates administrative overhead and human error—this architecture uses attribute-based dynamic groups and group-based licensing.
Show Code
Download diagram SVG

3. Policy Enforcement & Deletion Protection Workflow

To prevent configuration drift and accidental outages, Azure Resource Manager evaluates incoming requests against Azure Policy and Resource Locks before executing changes.
Show Code
Download diagram SVG

4. Key Architectural Decisions & Business Impact


Governance Area	Implementation	Business & Security Outcome
Zero-Touch Onboarding
	Configured Dynamic User Group SG-IT-Dynamic using (user.department -eq "IT") paired with Group-Based Licensing and SSPR.	Eliminates manual ticket overhead for IT onboarding and reduces helpdesk password-reset calls.
Least-Privilege Isolation
	Scoped Finance Contributor rights strictly to RG-FINACE-Prod while granting IT leadership inherited Reader visibility from AZ 104 LABS.	Prevents lateral movement across departments while preserving centralized audit visibility.
External B2B Hardening
	Restricted external guest collaboration settings to block directory enumeration.	Prevents external auditors/vendors from viewing internal employee rosters or group structures.
Preventative FinOps Tagging
	Enforced CostCenter=FIN-101 via a Deny policy on Finance workloads and configured Department tag inheritance at the subscription scope.	Guarantees 100% cost-allocation accuracy for showback/chargeback reporting before resources are provisioned.
Blast-Radius Protection
	Applied a CanNotDelete resource lock on RG-IT-Shared.	Protects shared core infrastructure from accidental deletion, overriding even Subscription Owner privileges.
Proactive Cost Guardrails
	Configured monthly subscription budgets with automated alerts at 80% actual and 100% forecasted spend, alongside Azure Advisor audits.	Prevents unexpected cloud bill overruns through early-warning thresholds.


5. Verification & Proof of Work

All controls were validated end-to-end in a live Azure tenant (sensitive Tenant IDs, Subscription IDs, and personal PII have been sanitized):

Identity & Access Management

• screenshots/entra-users-attributes.png — Provisioned internal identities (Alice, Bob, Charlie) with populated department/location attributes and invited B2B guest.
• screenshots/entra-dynamic-group.png — Dynamic membership rule evaluation automatically populating SG-IT-Dynamic.
• screenshots/entra-group-licensing.png — Active group-based Entra ID P2 license assignment.
• screenshots/entra-sspr-test.png — End-to-end Self-Service Password Reset validation in an isolated browser session.
• screenshots/entra-guest-settings.png — Hardened External Collaboration settings restricting guest directory permissions.

Hierarchy & RBAC Isolation

• screenshots/rbac-management-groups.png — Management group hierarchy (Tenant Root Group > AZ 104 LABS > Azure subscription 1).
• screenshots/rbac-check-access.png — IAM Check access diagnostic confirming Charlie inherited Reader permissions from the Management Group scope.
• screenshots/rbac-scope-isolation.png — Verified Bob only sees RG-FINACE-Prod in the Azure Portal (RG-IT-Shared completely hidden).

Policy, Locks & FinOps Governance

• screenshots/policy-assignments.png — Active Azure Policy assignments across Subscription and Resource Group scopes.
• screenshots/policy-deny-test.png — Real-time RequestDisallowedByPolicy rejection when attempting to deploy a Virtual Network without the mandatory CostCenter tag.
• screenshots/governance-resource-lock.png — CanNotDelete lock blocking a Subscription Owner from deleting RG-IT-Shared.
• screenshots/cost-budget-alert.png — Configured monthly budget with actual and forecasted threshold alerts.

6. How to Reproduce This Lab

1. Identity Provisioning: Activate an Entra ID P1/P2 trial, provision department-tagged users, create SG-IT-Dynamic (user.department -eq "IT") and SG-Finance-Team, enable SSPR, and restrict B2B guest access.
2. Hierarchy & RBAC: Elevate Root Access in Entra ID Properties, create Management Group AZ 104 LABS, nest the target subscription, provision RG-FINACE-Prod and RG-IT-Shared, and assign scoped RBAC roles.
3. Governance Guardrails: Assign Require a tag and its value on resources (CostCenter: FIN-101) at the Finance RG scope, Inherit a tag from the resource group if missing (Department) at the Subscription scope, apply a CanNotDelete lock on RG-IT-Shared, and set up Cost Management Budgets.
