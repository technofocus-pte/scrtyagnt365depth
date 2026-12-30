<!--
lab:
  title: 'Lab 03: Conditional Access for Agent Identities'
  description: In this lab, MOD Administrator creates a Conditional Access policy in the Microsoft Entra admin center that blocks high-risk agent identities, and uses the What If tool to check when the policy applies to the Caldova Procurement Agent. You also explore the guided setup, which is a second way to create policies for agents.
  duration: 10 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Entra
-->

# Lab 03: Conditional Access for Agent Identities

## Introduction

In Lab 02, Caldova assigned an owner to the **Caldova Procurement Agent** identity and tested how to disable it. Disabling an identity is a manual step. Caldova's Chief Information Security Officer (CISO) also wants an automatic control: if an agent identity shows signs of compromise, it must be blocked without waiting for an administrator.

In this lab, **MOD Administrator** creates a Conditional Access policy that blocks high-risk agent identities, and uses the **What If** tool to check the result before the policy is enforced.

---

### Objectives

- Create a Conditional Access policy that blocks high-risk agent identities.
- Use the What If tool to check when the policy applies to the Caldova Procurement Agent.
- Explore the guided setup for creating a policy plan that blocks risky agents.

---

## Lab Duration

Estimated time: **10 minutes**

---

## Prerequisites

- Complete Lab 02. The **Caldova Procurement Agent (Microsoft Copilot Studio)** identity must be **Active**.

---

## Exercise 1: Block High-Risk Agent Identities

### Task 1: Create the Policy Manually

1. Open a new browser tab and go to the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++). Sign in as `admin@<TenantName>` if prompted.

1. In the left navigation pane, under **Entra ID**, select **Conditional Access** (1), and then select **Policies** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image1.png)

1. Review the policies in the list. Confirm that their **State** is **Report-only**.

    >[!Important] The policies that start with **CA:** are part of the lab environment. Do not change or delete them.

1. On the **Conditional Access | Policies** page, select **+ New policy**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image2.png)

1. In the **Name** box, enter `Caldova - Block High-Risk Agents` (1). Under **Users, agents or workload identities**, select **0 users, agents or workload identities selected** (2). In the **What does this policy apply to?** list, select **Agents** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image3.png)

1. Under **Include**, select **All agent identities**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image4.png)

1. Under **Target resources**, select **No target resources selected** (1). Confirm that **Select what this policy applies to** is set to **Resources (formerly cloud apps)**. Under **Include**, select **All resources (formerly 'All cloud apps')** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image5.png)

1. Under **Conditions**, select **0 conditions selected** (1). Under **Agent risk**, select **Not configured** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image6.png)

1. In the **Agent risk** pane, set **Configure** to **Yes** (1). Under **Configure agent risk levels needed for policy to be enforced**, select **High** (2), and then select **Done** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image7.png)

1. Under **Access controls** > **Grant**, select **0 controls selected** (1). Confirm that **Block access** is selected (2), and then select **Select** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image8.png)

1. Under **Enable policy**, confirm that **Report-only** is selected (1), and then select **Create** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image9.png)

    >[!Note] In report-only mode, Microsoft Entra evaluates the policy but does not enforce it. In production, review the results in report-only mode first, and then set the policy to **On**.

1. On the **Policies** page, confirm that **Caldova - Block High-Risk Agents** appears with the state **Report-only**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image10.png)

---

### Task 2: Check the Policy with the What If Tool

The What If tool simulates a sign-in and shows which policies apply. It evaluates policies that are on or in report-only mode.

>[!Note] The values that you select in this task, including the risk level, are only for the simulation. They do not change the agent or its actual risk.

1. In the Microsoft Entra admin center, on the **Conditional Access | Policies** page, select **What if**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image11.png)

1. Under **Identity**, in the **Select identity type** list, select **Agent identities**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image12.png)

1. Under **Agent identity**, select **Edit agent identity**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image13.png)

1. In the **Agent identities** pane, select **Caldova Procurement Agent (Microsoft Copilot Studio)** (1), and then select **Select** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image14.png)

1. Under **Sign-in conditions**, in the **Agent risk** list, select **High** (1). Under **Target resource**, confirm that **Select target type** is set to **Cloud apps**, and then select **+ Select cloud app** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image15.png)

1. In the **Resources** pane, find and select **Microsoft SharePoint Online** (1), and then select **Select** (2). The agent's knowledge source is stored in SharePoint.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image16.png)

1. Select **What if** (1). Under **Evaluation result**, on the **Policies that will apply** tab, confirm that **Caldova - Block High-Risk Agents** is listed with the grant control **Block access** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image17.png)

1. In the **Agent risk** list, select **No risk**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image18.png)

1. Select **What if** again (1). On the **Policies that will apply** tab, confirm that the result changes to **0 policies found** (2). The policy does not apply because the agent is not at high risk.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image19.png)

    >[!Important] This policy applies when an agent signs in with its own identity. When an agent works on behalf of a signed-in user, Conditional Access policies apply to the user instead. In production, use policies for both.

---

### Task 3: Explore the Guided Setup

There are two ways to create Conditional Access policies for agents. In Task 1, you created one policy manually, for agents that sign in with their own identity. The guided setup creates one policy plan with three rules, which also cover the other ways that agents access resources. In this task, you go through the guided setup without creating the plan.

1. In the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++), in the left navigation pane, under **Entra ID**, select **Conditional Access** (1). On the **Overview** page, in the **Conditional Access for agent** banner, select **Get started** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image20.png)

1. On the **Choose a protection goal** page, under **Block risky agents**, select **View recommended setup**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image21.png)

1. Review the three recommended rules, and then close the **Recommended setup** pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image22.png)

    | Rule | Applies to |
    |---|---|
    | **Block high risk assistive agents** | Agents that act on behalf of a signed-in user |
    | **Block high risk autonomous agents** | Agents that use their own agent identity |
    | **Block high risk agent users** | Agents that use their own user account |

1. Select **Block risky agents** (1), and then select **Continue** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image23.png)

1. In the **Policy plan name** box, enter `Block High-Risk Agents` (1). Under **Block access at these agent risk levels**, confirm that **High only** is selected (2), and then select **Fully customize** (3). This option lets you check the state of each rule.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image24.png)

1. On the **Plan details** tab, under **Shared conditions**, confirm that **Agent risk** is set to **High**. Then select **Next: Rule information**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image25.png)

1. On the **Rule information** tab, confirm that **State** is set to **Report-only** (1), and then select **Next: Review + create** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image26.png)

1. On the **Review + create** tab, scroll down and confirm that all three rules show **Report-only** (1), and then select **Cancel** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2003/media/image27.png)

    >[!Important] Do not select **Create**. The policy that you created in Task 1 is enough for this lab.

>[!Note] To check the risk level of your agents at any time, in the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++), go to **ID Protection** > **Risky agents**.

---

## Summary

In this lab, you created the **Caldova - Block High-Risk Agents** policy in report-only mode. You used the What If tool to confirm that the policy applies to the **Caldova Procurement Agent** when its risk is high, and does not apply when there is no risk.

You also explored the guided setup, which creates a policy plan with three rules that block risky agents.

In Lab 04, you protect the procurement files that the agent uses with a sensitivity label and a data loss prevention (DLP) policy in Microsoft Purview.
