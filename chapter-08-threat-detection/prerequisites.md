# Prerequisites - Chapter 8: Threat detection and runtime protection (Defender)

> **Goal:** Prepare the accounts, access, and test assets needed for this chapter and its selected optional paths.

Apply the [shared PoC preparation guidance](../README.md#prerequisites-and-reading-order) and agree the [chapter outcomes](README.md#-what-you-proved). Finish dependent build steps before their tests.

## Table of contents

- [Tenant readiness](#tenant-readiness)
- [Prepare accounts and role assignments](#prepare-accounts-and-role-assignments)
- [Audit recording](#audit-recording)
- [Test assets and dependencies](#test-assets-and-dependencies)
- [Security for AI preparation sequence](#security-for-ai-preparation-sequence)
- [Enable security for AI](#enable-security-for-ai)
- [Connect the Microsoft 365 connector](#connect-the-microsoft-365-connector)
- [Connect Copilot Studio real-time protection](#connect-copilot-studio-real-time-protection)
- [Prepare real-time protection rules](#prepare-real-time-protection-rules)
- [Prepare a published Foundry agent (optional)](#prepare-a-published-foundry-agent-optional)
- [Prepare local runtime protection (optional)](#prepare-local-runtime-protection-optional)
- [Prepare a custom detection rule (optional)](#prepare-a-custom-detection-rule-optional)
- [Prepare test cases and baselines](#prepare-test-cases-and-baselines)
- [Setup troubleshooting](#setup-troubleshooting)
- [Plan propagation and test timing](#plan-propagation-and-test-timing)
- [References](#references)

---

## Tenant readiness

**Documentation:** [Get started with Microsoft Agent 365](https://learn.microsoft.com/microsoft-agent-365/get-started) · [Agent management in the Microsoft 365 admin center](https://learn.microsoft.com/microsoft-365/admin/manage/agent-365-overview) · [Frontier program](https://learn.microsoft.com/microsoft-agent-365/frontier)

Confirm an Agent 365-eligible license and onboarding before enabling agent security. Use the [setup permissions](#setup-permissions) for preparation and [8.1 Required permissions](README.md#81-required-permissions) for testing.

Follow the [shared tenant readiness check](../README.md#tenant-readiness) using the chapter permissions and feature prerequisites linked above.

---

## Prepare accounts and role assignments

Alongside the [shared setup and reviewer accounts](../README.md#least-privilege-model), prepare the following scenario accounts:

| Account | Purpose |
|---|---|
| Standard test user | Runs the runtime-protection test prompts and verifies containment. No admin role. |
| Maker account | Prepares the published Copilot Studio agent and any optional Foundry test agent. |
| Controlled recipient mailbox | Receives any permitted test email from the Copilot Studio agent. Use only the controlled recipient prepared for the email-agent tests. |

Assign the [setup permissions](#setup-permissions) and the [test permissions](README.md#81-required-permissions) using the shared model. Verify each account can access the pages needed for its tasks.

### Setup permissions

| Task | Least-privilege role |
|---|---|
| Enable Security for AI, connect Microsoft 365, verify Copilot Studio onboarding, migrate legacy onboarding if applicable, manage protection rules, and configure prompt evidence | Security Administrator |
| Add the synthetic test document and verify the Copilot Studio knowledge source, tools, and publication | PoC maker account from Chapter 7 |
| (Optional) Publish the Foundry test agent to Microsoft 365 Copilot and Teams | Foundry User on the Foundry project; AI Administrator for approval if organizational publication is selected |
| (Optional) Configure local runtime protection and device prompt evidence on a test device | Local administrator for elevated PowerShell |
| (Optional) Deploy local runtime protection policies | Permission to manage endpoint security policies in Defender, or an Intune role such as Policy and Profile Manager |
| (Optional) Create an Advanced Hunting custom detection | Security Administrator |

Security Operator can manage custom detections only when Defender for Endpoint RBAC is off. When it is on, the operator also needs **Manage Security Settings**. Use the documented setup roles rather than elevating the read-only reviewer.

---

## Audit recording

**Documentation:** [Turn auditing on or off](https://learn.microsoft.com/purview/audit-log-enable-disable) · [Audit logs for Copilot and AI applications](https://learn.microsoft.com/purview/audit-copilot)

Performed by a member of **Audit Manager**. Follow the [shared audit recording check](../chapter-05-lifecycle-audit/prerequisites.md#audit-recording) before the activity to be reviewed.

---

## Test assets and dependencies

**Documentation:** [Enable security for AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai) · [Protect AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/defender-security-for-ai) · [Enable security for AI agents using Microsoft Defender – Connect data sources](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai#connect-data-sources) · [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)

- Verify the required inventory using [Chapter 1 – Agent discovery and inventory](../chapter-01-agent-discovery/README.md). Agent 365 must be onboarded in the tenant before you enable security for AI agents.
- **Copilot Studio test agent:** use the Copilot Studio email agent from [7.6 Copilot Studio email agent and publication](../chapter-07-sensitive-data-protection/README.md#76-copilot-studio-email-agent-and-publication). It has a SharePoint knowledge source and the **Send an email (V2)** tool, and is published to Microsoft 365 Copilot and Teams. Verify that it uses the **standard agent harness**, the supported harness for Defender real-time protection. Coverage is limited to tool invocations. Complete the Chapter 7 tests before you run 8.5, because 8.5.6 blocks this agent.
- (Optional, Foundry in scope) Prepare a published agent from [1.2.2 Create and publish a Foundry test agent](../chapter-01-agent-discovery/README.md#122-create-and-publish-a-foundry-test-agent), then complete [Foundry preparation](#prepare-a-published-foundry-agent-optional).
- (Optional, local agents in scope) Prepare the Windows test device onboarded to Defender for Endpoint, as described in [9.2 Tenant and device prerequisites](../chapter-09-shadow-ai-local-agents/README.md#92-tenant-and-device-prerequisites), with a supported local AI agent installed.
- Ownerless-agent governance (identify ownerless agents, reassign ownership, Agent management rules) is covered in [5.5 Govern ownerless agents](../chapter-05-lifecycle-audit/README.md#55-govern-ownerless-agents). This chapter only links to it.
- Shadow AI and local agent discovery in the Microsoft 365 admin center are covered in [Chapter 9 – Shadow AI and local agents](../chapter-09-shadow-ai-local-agents/README.md). This chapter only covers the optional Defender for Endpoint runtime protection for local agents (8.6).
- Detection and investigation of AI agent threats in Microsoft Defender is in public preview. Copilot Studio real-time protection and automatic tenant-level onboarding are in public preview; verify rollout availability before testing.


**Check result**
- Each asset needed for the selected paths is prepared or has a named build task that will finish before its dependent tests.

---

## Security for AI preparation sequence

**Documentation:** [Enable security for AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai) · [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection) · [AI agent runtime protection in Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/configure-ai-agent-runtime-protection)

Complete the shared cloud-agent connection, Copilot Studio onboarding verification (and legacy migration if applicable), and rule preparation below before testing. Prepare Foundry or local runtime protection only when those paths are selected. Estimates cover hands-on work; service rollout and approval waits are separate.

| Preparation | Estimated hands-on time |
|---|---|
| [Enable security for AI](#enable-security-for-ai) | ~5-10 min |
| [Connect Microsoft 365](#connect-the-microsoft-365-connector) | ~10-15 min |
| [Verify Copilot Studio onboarding](#connect-copilot-studio-real-time-protection) | ~5-10 min; allow additional time to migrate existing blocking coverage |
| [Prepare protection rules](#prepare-real-time-protection-rules) | ~5-10 min |
| [Prepare a published Foundry agent (optional)](#prepare-a-published-foundry-agent-optional) | ~10-15 min if the agent is already built |
| [Prepare local runtime protection (optional)](#prepare-local-runtime-protection-optional) | ~15-25 min |

**Check result**
- Each selected setup section's **Check result** is confirmed before its dependent tests.

---

## Enable security for AI
**Documentation:** [Enable security for AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai) · [Protect AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/defender-security-for-ai)

When you onboard to Agent 365, security for AI agents is enabled automatically, including AI agent discovery, security posture assessment, and threat detection.

### Review the Get started checklist
Performed by **Security Administrator**.
1. Sign in to the Microsoft Defender portal at `https://security.microsoft.com`.
2. Go to **Settings** > **Security for AI** > **Get started**.
3. Confirm that the **Enable** toggle is on. It is on by default. Switching it to **Off** stops collecting data for AI agents; leave it on for the PoC.
4. Review the setup checklist. It shows the status of the required and optional data sources:
   - **Agent 365**: provides unified visibility into AI agents and is marked **Done** automatically.
   - **Microsoft 365 connector**: complete [Connect the Microsoft 365 connector](#connect-the-microsoft-365-connector).
5. Complete [Copilot Studio onboarding verification](#connect-copilot-studio-real-time-protection). An existing **Copilot Studio** onboarding entry is relevant to the legacy migration below, not a new per-environment connection requirement.

**Check result**
- The **Enable** toggle is on.
- **Agent 365** shows **Done**.

---

## Connect the Microsoft 365 connector
**Documentation:** [Enable security for AI agents using Microsoft Defender – Connect data sources](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai#connect-data-sources) · [Detect and investigate threats to AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-detection-protection)

The Microsoft 365 connector provides investigation and advanced hunting capabilities for AI agent activity, and collects the Agent 365 observability data that near-real-time detections rely on.

### Connect Microsoft 365 components
Performed by **Security Administrator**.
1. On **Settings** > **Security for AI** > **Get started**, select the **Microsoft 365 connector** step.
2. On the **Select Microsoft 365 components** step, select at least the two components required for AI agent monitoring:
   - **Microsoft Entra ID Management events**: audit admin activities performed in Microsoft Entra ID.
   - **Microsoft 365 activities**: audit activities performed by users in your Microsoft 365 apps.

   **Microsoft Entra Users and groups** is a prerequisite for all monitoring capabilities and is selected by default.
3. Select **Connect Microsoft 365** to complete the connector setup.

**Check result**
- The **Microsoft 365 connector** step shows **Connected** on the **Get started** page.

> For Copilot Studio agents, if the Microsoft 365 connector isn't connected, alerts and incidents related to agent actions don't appear in the Microsoft Defender portal. Connect it before you run the tests in 8.5; verify blocking separately through the enabled rule and runtime evidence.

---

## Connect Copilot Studio real-time protection
**Documentation:** [Enable security for AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai) · [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)

Automatic **tenant-level onboarding** began rolling out in public preview on **November 22, 2026**, for supported Copilot Studio agents in tenants with Security for AI agents enabled. This is the default path for this runbook; it replaces the previous Defender integration URL, application registration/federated identity credential, and per-environment provider setup.

> **Action required by December 23, 2026:** The existing Copilot Studio onboarding experience retires on this date. Existing blocking settings **do not migrate**. First disable the old onboarding, then re-create and enable blocking rules before December 23. After retirement, agents without an enabled blocking rule operate in audit mode: security alerts can be generated, but actions aren't blocked.

### Verify automatic tenant-level onboarding readiness
Performed by **Security Administrator**, with the **PoC maker account** verifying the agent configuration.

1. Complete [Enable security for AI](#enable-security-for-ai) and confirm that the [Microsoft 365 connector](#connect-the-microsoft-365-connector) shows **Connected**.
2. Verify that the Copilot Studio test agent uses the **standard agent harness**. Real-time protection for Copilot Studio is in preview and evaluates **tool invocations only**.
3. Open **Settings** > **Security for AI** > **Policies & rules** > **Real-time protection** and confirm that the **Default** rule is listed. If blocking is in scope, verify that the test agent can be selected when preparing a scoped rule; only agents with a Microsoft Entra agent ID appear in the selection list.
4. Determine whether the tenant previously used the legacy Copilot Studio onboarding experience. If so, complete [Migrate existing Copilot Studio onboarding](#migrate-existing-copilot-studio-onboarding) before testing.
5. Record the tenant's available experience and any rollout blocker. Automatic onboarding is a gradual preview rollout, not a guarantee of availability in every tenant. If the new experience isn't available, record the affected test as blocked; don't provision the retiring integration as the default workaround.

**Check result**
- Security for AI is enabled, the Microsoft 365 connector is **Connected**, the test agent uses the supported harness, and the rule-management prerequisites are met.
- Legacy migration is complete or recorded as not applicable. Configuration alone doesn't prove runtime coverage: verify audit activity and any selected blocking pass in [8.5](README.md#85-test-runtime-protection-end-to-end) and correlate `BehaviorInfo` evidence in [8.4.4](README.md#844-query-alerts-and-real-time-protection-events).

### Migrate existing Copilot Studio onboarding
Performed by **Security Administrator**. Skip this task if the tenant never used the legacy onboarding experience.

1. Record the existing blocking coverage, including affected agents and threat scenarios, so it can be re-created and verified.
2. In the Defender portal, go to **Settings** > **Security for AI** > **Get started** > **Copilot Studio** and disable the existing onboarding.
3. Re-create the required blocking rules under **Settings** > **Security for AI** > **Policies & rules** > **Real-time protection**, following [Prepare real-time protection rules](#prepare-real-time-protection-rules). Set the migrated rules' **Status** to on, review scope, exclusions, and detection types against the recorded coverage, and create them **before December 23, 2026**. Don't assume the old blocking settings transfer.
4. Verify that each migrated rule is enabled and covers the intended agents and scenarios. Use an approved test to confirm a matching tool invocation is blocked and correlate the block event in `BehaviorInfo`; rule configuration alone isn't enforcement evidence.
5. Record the migration time, recreated rule names, scope, status, and runtime verification results. Keep migrated operational blocking rules enabled. The optional disabled PoC comparison rule below is separate; don't disable operational rules to obtain an audit-only baseline.

**Check result**
- Legacy onboarding is disabled; the required replacement blocking rules are re-created and enabled, with blocking evidence recorded. If migration or verification is incomplete, record the protection gap and don't report blocking as maintained.

---

## Prepare real-time protection rules
**Documentation:** [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)

Performed by **Security Administrator**.

For cloud agents, there are two types of real-time protection rules:
- **Default rule**: audits all agents, recording matching activity as a behavior without stopping the action.
- **Custom rules**: block matching actions before they execute and record the behavior.

When Defender audits or blocks an action, it records the event as a behavior in the `BehaviorInfo` table. Near-real-time threat detection uses Agent 365 observability data to generate alerts; assess those alerts separately from real-time protection behaviors. An alert alone doesn't prove blocking, and the absence of an alert doesn't prove that a blocking rule failed.

1. Go to **Settings** > **Security for AI** > **Policies & rules** > **Real-time protection**.
2. Confirm that the built-in **Default** rule is listed.
3. Go to **Settings** > **Security for AI** > **Prompt evidence collection** and review the **Enabled** toggle. When enabled (the default), each alert includes as evidence only the portions of user prompts or agent responses identified as suspicious, with sensitive data and secrets redacted. Agree with the customer whether to keep it on for the PoC.
4. (Optional, for the blocking pass in 8.5.3) Create a custom rule for the test agent:
   1. Select **Create rule**.
   2. On the **Rule details** step, set the rule **Status** to off, enter the **Rule name** `A365 PoC - block test agent` and a **Rule description**, then select **Next**.
   3. Under **Scope**, choose specific agents and select the Copilot Studio test agent. Use a separate rule scoped to the Foundry test agent if that path is selected.
   4. Under **Detection types**, select the agreed scenarios from **Malicious content propagation**, **Secret exfiltration**, **Evasion techniques**, and **Unsafe email domain**, then select **Apply**. Only agents with a Microsoft Entra agent ID appear in the selection list.
   5. Select **Next**, confirm the rule name, description, action, scope, detection rules, and status, then select **Create**.

For [legacy migration](#migrate-existing-copilot-studio-onboarding), use the same rule-creation workflow but **enable** the replacement rules and preserve the required operational scope and exclusions. The off status above applies only to the separate PoC comparison rule. If an enabled operational rule covers the test agent, select a separate approved test agent outside that scope or record the audit-only pass as blocked; don't disable operational protection for the comparison.

**Check result**
- The **Default** rule is listed, and prompt evidence collection is set as agreed.
- (Optional) The PoC comparison rule is listed, scoped to the test agent, and not enabled until 8.5.3. Any migrated operational blocking rules remain enabled.

---

## Prepare a published Foundry agent (optional)

**Documentation:** [Detect and investigate threats to AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-detection-protection) · [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection) · [Transition agent security capabilities to Agent 365](https://learn.microsoft.com/defender-xdr/security-for-ai/transition-agent-security-to-agent-365) · [Publish agents to Microsoft Copilot and Microsoft Teams](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot)

**Defender for Cloud is not a prerequisite for these Foundry agent tests.** Agent discovery, posture, and agent-specific threat detection use Agent 365 and its observability data in Microsoft Defender. The Defender for AI Services plan remains relevant to Foundry **models**, such as Azure OpenAI, and separate infrastructure protection. Enable that plan only for a separately agreed model or infrastructure scenario; see [Enable threat protection for AI services](https://learn.microsoft.com/azure/defender-for-cloud/ai-onboarding).

Performed by **Foundry User** on the project (publication), **Security Administrator** (Defender configuration), and the **standard test user** (access check).

1. Complete [Enable security for AI](#enable-security-for-ai) and [Connect the Microsoft 365 connector](#connect-the-microsoft-365-connector). Foundry agents send observability data to Microsoft 365 by default; confirm activity arrives rather than assuming it does.
2. Select the tested active version of the Foundry agent and publish it to Microsoft 365 Copilot and Teams using the linked publishing guide. Threat detection doesn't support unpublished agents or playground-only sessions. Current direct publishing handles Teams bot registration; a separate Azure Bot Service resource isn't required.
3. Use a publication scope approved for the PoC. With **Just you**, sharing a link doesn't grant Foundry permissions: participants need the required project permissions. With **People in your organization**, obtain approval in the Microsoft 365 admin center and verify the applicable app access policies before testing.
4. Confirm the standard test user can open the agent in its published channel.
5. In Defender, verify the agent appears in **Assets** > **AI agents** and record its agent identifiers. Confirm a benign invocation appears in `CloudAppEvents` using [8.4.3](README.md#843-trace-agent-activity-in-cloudappevents).
6. If a blocking pass is selected, prepare a separate disabled rule scoped to the Foundry test agent as in [Prepare real-time protection rules](#prepare-real-time-protection-rules). Foundry coverage includes user requests, agent responses, tool invocations, and tool responses.

**Check result**
- The published agent is accessible to the test account, its inventory and activity are visible in Defender, and any optional block rule is scoped to it and disabled before the audit pass.

---

## Prepare local runtime protection (optional)
**Documentation:** [Set up AI agent runtime protection with Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/configure-ai-agent-runtime-protection) · [AI agent runtime protection with Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/ai-agent-runtime-protection-overview) · [AI agent runtime protection support matrix](https://learn.microsoft.com/defender-endpoint/ai-agent-support-matrix#ai-agent-runtime-protection-support) · [AI agent runtime protection demonstration](https://learn.microsoft.com/defender-endpoint/defender-endpoint-demonstration-ai-agent-runtime-protection)

Run this section only if local AI agents are in scope. Local agents are onboarded separately from cloud agents. Runtime protection is in **public preview on Windows**; available inspection points and blocking capabilities depend on the agent, agent mode, version, and inspection method. Discovery support doesn't imply runtime-protection support. Discovery of local agents and Shadow AI is covered in [Chapter 9 – Shadow AI and local agents](../chapter-09-shadow-ai-local-agents/README.md).

Prerequisites on each test device:
- The organization has a Microsoft Defender for Endpoint Plan 2, Microsoft 365 E5, Microsoft Agent 365, or Microsoft 365 E7 license. Intune deployment also requires an applicable Intune subscription.
- The device is onboarded to Defender for Endpoint, and Microsoft Defender Antivirus is running in active mode with real-time protection enabled.
- The device runs a supported version of Windows, and Microsoft Defender Antivirus has the latest platform, engine, and security intelligence updates.
- The installed agent, agent mode, version, and chosen inspection method match the [runtime-protection support matrix](https://learn.microsoft.com/defender-endpoint/ai-agent-support-matrix#ai-agent-runtime-protection-support). Record this combination for the test; don't use the discovery tables as the protection support list.

Two runtime protection methods are available, each with the modes `Disabled`, `Audit`, and `Block`:
- `AiAgentProtection`: agent-native event inspection, for supported agents that expose vendor-supported event interfaces, such as Claude Code and GitHub Copilot CLI. Use the matrix for the current supported combinations.
- `AiAgentNetworkInspection`: network inspection, for agents that don't expose vendor-supported agent event interfaces. Network inspection doesn't support agents that use certificate pinning or HTTP/3.

Microsoft recommends a phased rollout: **Test** in audit mode on a small set of devices, **Review** alerts for one to two weeks, **Deploy** in audit mode to more device groups, then **Enforce** with block mode.

Agree the inspection method and mode for each PoC pass, and the device-level prompt evidence setting below. Begin in audit mode. If an optional blocking pass is selected, have the setup administrator prepare the approved mode before that pass; don't change production-device policies for a demonstration.

### Turn on runtime protection on a single test device
Performed by **local administrator** in an elevated PowerShell session (**Run as administrator**) on the test device.
1. Verify that `AntivirusSignatureVersion` is `1.451.224.0` or later:

   ```powershell
   Get-MpComputerStatus | Select-Object AntivirusSignatureVersion
   ```

2. Run only the command or commands for the supported inspection methods selected for the test. Enable either method or both; both aren't required. Start in audit mode:

   ```powershell
   Set-MpPreference -AiAgentProtection Audit
   ```

   ```powershell
   Set-MpPreference -AiAgentNetworkInspection Audit
   ```

3. Verify the current settings:

   ```powershell
   Get-MpPreference | Select-Object AiAgentProtection, AiAgentNetworkInspection
   ```

4. Close the PowerShell window and any terminal windows used to run agents. Then open a new terminal window before starting the agent.

For an approved blocking pass on this test device, run the selected inspection command with `Block` instead of `Audit`, then repeat the settings check and reopen sessions. Use the managed policy instead if it controls the effective value.

**Check result**
- `Get-MpPreference` returns `Audit` (`2`) for each method selected for the audit pass. For both settings, numerical values are `0` = `Disabled`, `1` = `Block`, and `2` = `Audit`; don't interpret `1` as audit mode.
- Record any managed configuration source. Managed policy takes precedence over local PowerShell preferences; verify effective settings instead of assuming a successful command changed the policy.

### Configure device prompt evidence collection
**Documentation:** [Configure prompt evidence collection](https://learn.microsoft.com/defender-endpoint/configure-ai-agent-runtime-protection#configure-prompt-evidence-collection) · [Prompt evidence collection and privacy](https://learn.microsoft.com/defender-endpoint/ai-agent-runtime-protection-overview#prompt-evidence-collection)

Performed by **local administrator** for a local preference, or the **policy administrator** for managed devices.

Device-level `PromptEvidenceCollection` is separate from the cloud-agent prompt evidence toggle in [Prepare real-time protection rules](#prepare-real-time-protection-rules). When enabled, prompt data and tool calls, including arguments, are sent to the cloud **in their original form, without redaction** and can appear in alerts. Agree the setting against the organization's data-handling requirements and use synthetic test content only.

1. Verify the October 2026 Defender Antivirus platform and engine updates or later: platform version family `4.18.26100.x` and engine version family `1.1.26100.x`.

   ```powershell
   Get-MpComputerStatus | Select-Object AMProductVersion, AMEngineVersion
   ```

2. Set the agreed value through managed policy or, for a local preference, run **one** of these commands in elevated PowerShell:

   ```powershell
   Set-MpPreference -PromptEvidenceCollection $true
   ```

   ```powershell
   Set-MpPreference -PromptEvidenceCollection $false
   ```

3. Record the device settings and, for managed devices, their effective values and policy sources:

   ```powershell
   Get-MpPreference | Select-Object AiAgentProtection, AiAgentNetworkInspection, PromptEvidenceCollection
   ```

**Check result**
- Collection is explicitly configured as agreed. Don't assume a default: Microsoft documents a staged default change, and explicit settings take precedence.
- Disabling collection doesn't disable runtime protection, but limits detections that depend on the content sent to the cloud. Record this limitation with the test result.

### Deploy runtime protection with a policy
Performed by an account with **permission to manage endpoint security policies** (Defender portal) or an Intune role such as **Policy and Profile Manager** (Intune).

From the Defender portal:
1. On the **Windows policies** tab of the **Endpoint security policies** page (`https://security.microsoft.com/policy-inventory?osPlatform=Windows`), select **Create new policy**.
2. For **Select platform**, select **Windows**. For **Select template**, select **Microsoft Defender AI agent runtime protection**.
3. On the **Configuration settings** page, configure the selected settings using the table below.
4. Complete the wizard and assign the policy to a test device group. For devices managed through Defender for Endpoint security settings management that aren't enrolled in Intune, assign the policy to Microsoft Entra device groups.

From Intune:
1. In the Intune admin center at `https://intune.microsoft.com`, on the **Endpoint security | Overview** page, go to **Manage** > **Antivirus** and select **Create policy**.
2. For **Platform**, select **Windows**. For **Profile**, select **Microsoft Defender AI agent runtime protection**.
3. On the **Configuration settings** page, configure the selected settings using the table below.
4. Complete the wizard, assign the policy to a test device group, and create the policy.

Both the Intune profile and Defender template expose these settings; a separate network-inspection platform script isn't required:

| Setting | PoC configuration |
|---|---|
| **Ai Agent Protection** (`AiAgentProtection`) | **Audit** for supported agent-native event inspection; leave disabled if not selected |
| **Ai Agent Network Inspection** (`AiAgentNetworkInspection`) | **Audit** for supported network inspection, independently of agent-native inspection; leave disabled if not selected |
| **Prompt Evidence Collection** (`PromptEvidenceCollection`) | Explicitly enable or disable as agreed in [device prompt evidence collection](#configure-device-prompt-evidence-collection); enabled collection sends original, unredacted content |

Use **Block** for the selected inspection method only when the approved blocking pass is ready. Close agent and terminal sessions and open a new terminal after the policy applies.

**Check result**
- In the Defender portal, open the device page, select the **Configuration management** tab, select **Effective settings**, and confirm the effective values and configuration sources for agent protection, network inspection, and prompt evidence collection.
- Record the device, supported agent/mode/version, selected inspection methods, effective protection modes, and agreed collection setting before [8.6](README.md#86-test-local-runtime-protection-optional).

---

## Prepare a custom detection rule (optional)
**Documentation:** [Create custom detection rules](https://learn.microsoft.com/defender-xdr/custom-detection-rules)

Performed by **Security Administrator**.

This rule alerts on tool executions by the PoC test agent. It shows that agent activity can drive custom SOC detections.

1. In **Advanced hunting**, run the following query with the agent identifier recorded in [8.4.3](README.md#843-trace-agent-activity-in-cloudappevents). It returns `Timestamp` and `ReportId` from the same event, and `AccountObjectId` to map the impacted account.

   ```kql
   let pocAgentIds = dynamic(["<agent identifier from 8.4.3>"]);
   CloudAppEvents
   | where ActionType in ("ExecuteToolBySDK", "ExecuteToolByGateway", "ExecuteToolByMCPServer")
   | extend resData = parse_json(tostring(RawEventData))
   | extend AgentId = tostring(resData.AgentId)
   | where AgentId in (pocAgentIds)
   | project Timestamp, ReportId, AccountObjectId, ActionType, AgentId
   ```

2. Select **Create detection rule**.
3. Enter the alert details: **Detection name** `A365 PoC - test agent tool execution`, **Frequency** **Every hour**, **Alert title**, **Severity**, **Category**, **Description**, and **Recommended actions**.
4. Map the impacted asset to the `AccountObjectId` column.
5. Don't add response actions. Set the rule scope, review the rule, and select **Create**. The rule runs immediately, then again based on the configured frequency.
6. Go to **Hunting** > **Custom detection rules** and confirm that the rule is listed and its **Status** is on.

**Check result**
- The rule is listed and enabled, with no automated response actions. Validate its triggered alert during [8.4.5](README.md#845-validate-a-custom-detection-optional).

---

## Prepare test cases and baselines
Performed by **Security Administrator** with the **PoC maker account**.

| # | Precondition | How to check |
|---|---|---|
| 1 | Security for AI is enabled and the Microsoft 365 connector shows **Connected** | [Security for AI checklist](#review-the-get-started-checklist), [Microsoft 365 connection](#connect-microsoft-365-components) |
| 2 | Automatic tenant-level onboarding readiness is verified; any legacy migration is complete with replacement blocking rules enabled | [Copilot Studio onboarding](#connect-copilot-studio-real-time-protection), [legacy migration](#migrate-existing-copilot-studio-onboarding) |
| 3 | The test agent uses the standard agent harness; the planned Defender blocking checks exercise tool invocations | Maker confirms the agent configuration against the supported scope in [Copilot Studio onboarding](#connect-copilot-studio-real-time-protection) |
| 4 | The test agent has a knowledge source and at least one tool: the SharePoint knowledge source and the **Send an email (V2)** tool of the 7.6 agent | Agent configuration in Copilot Studio (7.6.2, 7.6.3) |
| 5 | The test agent is published to Microsoft 365 Copilot and Teams, and the standard test user can use it there | Test user opens the agent (7.9.6) |
| 6 | The test agent appears in **Assets** > **AI agents** and in `AgentsInfo` | 8.3.1, 8.4.1 |
| 7 | The **Default** rule is listed; the optional PoC block rule is disabled and no enabled blocking rule covers the audit-pass agent | [Protection rules](#prepare-real-time-protection-rules); keep migrated operational rules enabled and resolve scope overlap before the audit pass |
| 8 | Baseline captured: risk level and risk indicators in Defender, **Risks** count in the registry | 8.3.2, 8.2.1 |
| 9 | For scenario 1, the PoC maker account has added an unlabeled test document with the injected content to the SharePoint site that the agent uses as knowledge (7.4) | The document is listed in the site library |

> Custom agents created in Copilot Studio include built-in protection against user prompt-injection attacks (UPIA) and cross-domain prompt injection attacks (XPIA), and block these attacks at runtime. Record the agent's response for each scenario.

Before testing, the PoC team replaces every `<to be added>` prompt with an approved test case, records the expected detection or rule type, and prepares any synthetic knowledge document needed for it. Never use real credentials or uncontrolled recipients. For the audit pass, verify that no existing blocking rule covers the test agent; don't change unrelated rules to force a result.

**Check result**
- All applicable preconditions are verified, test inputs are agreed, and baseline evidence is captured. Record excluded optional paths before opening the test chapter.


---

## Setup troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Settings** > **Security for AI** setup isn't available | The tenant isn't onboarded to Agent 365 | Onboard to Agent 365 (prerequisite), see [Tenant readiness](prerequisites.md#tenant-readiness) and [Chapter 1](../chapter-01-agent-discovery/README.md). |
| Microsoft 365 connector doesn't show **Connected** | Setup wasn't completed, or the required components weren't selected | Reopen the connector step, select **Microsoft Entra ID Management events** and **Microsoft 365 activities**, and select **Connect Microsoft 365**. |
| New Copilot Studio onboarding experience isn't available | Automatic tenant-level onboarding is still rolling out in preview | Verify [onboarding readiness](#verify-automatic-tenant-level-onboarding-readiness) and record a rollout blocker; don't create the retiring app/FIC and per-environment integration as a workaround. |
| Legacy onboarding was used, but blocking rules weren't re-created | Blocking settings don't migrate when the old experience retires on December 23, 2026 | Complete [legacy migration](#migrate-existing-copilot-studio-onboarding), enable replacement rules, and verify blocking separately from alerts. |
| Test agent isn't selectable in a protection rule | The agent may lack a Microsoft Entra agent ID | Verify its identity and inventory entry; only agents with a Microsoft Entra agent ID appear in the rule selection list. |
| Audit-only baseline conflicts with migrated blocking coverage | An enabled operational rule covers the PoC agent | Keep operational protection enabled; select a separate approved agent outside that scope or record the audit-only pass as blocked. |

---

## Plan propagation and test timing

**Documentation:** [Agent Registry](https://learn.microsoft.com/microsoft-365/admin/manage/agent-registry)

| Configuration | Propagation window to plan for |
|---|---|
| Risk signals in the Agent Registry compared with the source security portals | Up to 1 hour |

> ⚠️ **Watch out:** Allow for the documented propagation window and verify the actual configuration or signal before testing. Elapsed time alone is not proof that a change has applied.

---

## References

- [Get started with Microsoft Agent 365](https://learn.microsoft.com/microsoft-agent-365/get-started)
- [Agent management in the Microsoft 365 admin center](https://learn.microsoft.com/microsoft-365/admin/manage/agent-365-overview)
- [Frontier program](https://learn.microsoft.com/microsoft-agent-365/frontier)
- [Turn auditing on or off](https://learn.microsoft.com/purview/audit-log-enable-disable)
- [Audit logs for Copilot and AI applications](https://learn.microsoft.com/purview/audit-copilot)
- [Enable security for AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai)
- [Protect AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/defender-security-for-ai)
- [Enable security for AI agents using Microsoft Defender – Connect data sources](https://learn.microsoft.com/defender-xdr/security-for-ai/get-started-defender-security-for-ai#connect-data-sources)
- [Protect AI agents in real time using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-real-time-protection)
- [Enable threat protection for AI services](https://learn.microsoft.com/azure/defender-for-cloud/ai-onboarding)
- [AI agent runtime protection in Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/configure-ai-agent-runtime-protection)
- [Detect and investigate threats to AI agents using Microsoft Defender](https://learn.microsoft.com/defender-xdr/security-for-ai/ai-agent-detection-protection)
- [Transition agent security capabilities to Agent 365](https://learn.microsoft.com/defender-xdr/security-for-ai/transition-agent-security-to-agent-365)
- [Publish agents to Microsoft Copilot and Microsoft Teams](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot)
- [AI agent runtime protection with Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/ai-agent-runtime-protection-overview)
- [AI agent runtime protection support matrix](https://learn.microsoft.com/defender-endpoint/ai-agent-support-matrix#ai-agent-runtime-protection-support)
- [AI agent runtime protection demonstration](https://learn.microsoft.com/defender-endpoint/defender-endpoint-demonstration-ai-agent-runtime-protection)
- [Create custom detection rules](https://learn.microsoft.com/defender-xdr/custom-detection-rules)
- [Agent Registry](https://learn.microsoft.com/microsoft-365/admin/manage/agent-registry)

---

> **Ready?** Continue to the [chapter](README.md). →
