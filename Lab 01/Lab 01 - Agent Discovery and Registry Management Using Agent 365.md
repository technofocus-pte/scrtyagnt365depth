<!--
lab:
  title: 'Lab 01: Agent Discovery and Registry Management Using Agent 365'
  description: In this lab, MOD Administrator uses Microsoft Agent 365 in the Microsoft 365 admin center to review the agent overview, approve and publish the Caldova Procurement Agent, review its details, block and unblock it, and tag it. As homework, you export the agent inventory, check for agents without owners, explore Agent map, review shadow AI, and review agent management rules.
  duration: 10 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Agent 365
    - Microsoft 365
-->

# Lab 01: Agent Discovery and Registry Management Using Agent 365

## Introduction

The Caldova Procurement team built an agent, but no one can use it until an administrator approves it. Before that happens, Caldova's Chief Information Security Officer (CISO) wants proof that every agent is visible, reviewed, and can be stopped quickly.

In this lab, **MOD Administrator** uses the agent registry in the Microsoft 365 admin center to approve and publish the **Caldova Procurement Agent**, review what the agent can access, test the block and unblock controls, and tag the agent so that it is easy to find.

---

### Objectives

- Review the agent overview in the Microsoft 365 admin center.
- Approve and publish the Caldova Procurement Agent from the **Requests** list.
- Review the agent's details, users, data sources, and security information.
- Block and unblock the agent to test lifecycle controls.
- Create a tag and apply it to the agent.
- (Homework) Export the agent inventory.
- (Homework) Check for agents without owners.
- (Homework) Explore the agent landscape by using Agent map.
- (Homework) Review shadow AI.
- (Homework) Review agent management rules.

---

## Lab Duration

Estimated time: **10 minutes** in class (Exercise 1). Complete Exercise 2 as homework.

---

## Prerequisites

- Complete Lab 00. The **Caldova Procurement Agent** must show **Waiting for approval** in Copilot Studio.

---

## Exercise 1: Approve and Manage the Caldova Procurement Agent

### Task 1: Review the Agent Overview

1. Open a new browser tab and go to the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++). Sign in as `admin@<TenantName>` if prompted.

1. In the left navigation pane, expand **Agents**, and then select **Overview**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image1.png)

1. On the **Agent 365 overview** page, review the following cards:

    - **Agent registry**: The total number of agents in your organization.
    - **Pending requests for agents**: The number of requests that wait for admin approval. **Caldova Procurement Agent** is in this list.
    - **Agents at risk**: The number of agents with security risks.
    - **Agents without owners**: The number of agents whose owner has left the organization.

    >[!Note] In a new environment, usage cards such as **Active users** show zero.

---

### Task 2: Approve and Publish the Agent

1. In the left navigation pane of the Microsoft 365 admin center, select **All agents** (1), and then select the **Requests** tab (2). Select **Caldova Procurement Agent** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image2.png)

    >[!Note] The other pending requests in this list are part of the lab environment. Do not approve or reject them.

1. In the details pane, select the **Details**, **Data & tools**, and **Permissions** tabs to review the agent. Then select the **Requests** tab, and select **Publish to store**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image3.png)

1. On the **Publish agent to selected users** page, complete the following selections, and then select **Next** (4).

    - Under **Select users or groups who can install the agent**, select **All users** (1).
    - Under **Select users or groups who will have the agent pre-installed (optional)**, select **Specific users/groups** (2).
    - In the search box (3), search for and select **Allan Deyoung**. Confirm that he appears under **To be added**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image4.png)

1. On the **Review Security policy** page, confirm that **Template** is set to **Default protection for agents (except autopilots)** (1). Review the default protections, and then select **Next** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image5.png)

    >[!Note] Default policies are managed in their own security platform, such as Microsoft Entra. Applying the template does not confirm that each policy is enabled.

1. On the **Review permissions** page, confirm that the agent does not require any special permissions, and then select **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image6.png)

1. On the **Review and finish** page, review the settings, and then select **Publish**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image7.png)

1. When the **You published Caldova Procurement Agent** message appears, select **Done**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image8.png)

---

### Task 3: Review the Agent Details in the Registry

1. In the Microsoft 365 admin center, on the **All agents** page, confirm that the agent is no longer in the **Requests** list, and then select the **Registry** tab.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image9.png)

1. In the agent list, select the first **Caldova Procurement Agent** entry (1). In the details pane, confirm that **Channel** (2) shows both the Microsoft Copilot and Microsoft Teams icons.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image10.png)

    >[!Important] The registry lists the agent twice. This is expected. The entries are separate records for the same agent and have the same Entra agent ID. One entry shows both the Copilot and Teams channels, and the other shows only Copilot. Use the entry that shows **both channels** throughout this lab. If the first entry shows only Copilot, close the pane and select the other entry.

    >[!Note] If the agent does not appear, wait a few minutes, and then refresh the page.

1. On the **Details** tab, review the description, publisher type, version, and Entra agent ID. The **Owner** field is empty. In Lab 02, you assign an owner to the agent's identity.

1. Select the **Users** tab. Under **Installed for**, confirm that **Allan Deyoung** is listed under **Added users**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image11.png)

1. Select the **Data & tools** tab (1). Under **Knowledge**, confirm that the only knowledge source is **Procurement** (2). The **Sensitivity label** column shows **None**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image12.png)

1. Select the **Security** tab. Review **Dynamic agent risk** and **Identity protection**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image13.png)

    >[!Note] The overall risk of a new agent shows **None**.

---

### Task 4: Block and Unblock the Agent

1. In the Microsoft 365 admin center, in the agent details pane, select **Block**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image14.png)

1. In the **Block agent** dialog, read the message. Select the **Block agent** checkbox (1), and then select **Confirm** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image15.png)

    >[!Note] Blocking an agent also disables its agent ID in Microsoft Entra ID. Users can't install or use the agent, and it is removed for users who already installed it.

1. Close the details pane. In the agent list, confirm that the status of the entry you selected shows **Blocked**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image16.png)

1. Select the blocked **Caldova Procurement Agent** entry. In the details pane, select **Unblock**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image17.png)

1. In the **Unblock agent** dialog, select the **Unblock agent** checkbox (1), and then select **Confirm** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image18.png)

1. Confirm that the **Agent unblocked** message appears and that the status shows **Available**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image19.png)

1. Select the **Users** tab. Under **Installed for**, confirm that **Allan Deyoung** is still listed under **Added users**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image20.png)

    >[!Important] Leave the agent unblocked and installed for Allan Deyoung. You use it in the labs that follow.

1. Close the details pane.

---

### Task 5: Create a Tag and Apply It to the Agent

Tags are labels that help you organize and find agents, such as by team, function, or project. Tags don't change what an agent can do or access.

1. In the left navigation pane of the Microsoft 365 admin center, select **Settings** (1) under **Agents**, and then select **Tags** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image21.png)

1. In the **Tags** pane, enter `Procurement` in the text box (1), and then select **Create "Procurement"** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image22.png)

1. Confirm that the **Procurement** tag appears under **All tags**, and then close the pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image23.png)

    >[!Note] An organization can have up to 50 tags. Deleting a tag removes it from every agent that uses it.

1. Select **All agents** > **Registry**, and then select the **Caldova Procurement Agent** entry that shows both channels.

1. In the details pane, select **Add tag** (1), and then select **Procurement**. Confirm that the **Procurement** tag (2) appears next to the agent platform.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image24.png)

1. Close the pane.

---

## Exercise 2: Review the Agent Estate (Homework)

### Task 1: Export the Agent Inventory (Homework)

1. Go to the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++), and sign in as `admin@<TenantName>` if prompted. Select **Agents** > **All agents** > **Registry**, and then select **Export registry agents**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image25.png)

1. In the **Export** dialog, select **A list of agents** (1) and **All agents** (2), and then select **Export** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image26.png)

1. Open the downloaded file. Find the rows for **Caldova Procurement Agent**, and review the status, publisher type, owner, platform, and channel.

1. Close the file.

---

### Task 2: Check for Agents Without Owners (Homework)

1. In the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++), select **Agents** > **All agents** > **Registry**, and then select the **Without owners** card. Confirm that the list shows **No agents found**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image27.png)

    >[!Note] Shared agents can become ownerless when the user who created them is deleted from the organization. In production, assign a new owner to each agent in this list, or block or delete the agent.

1. Select the **Total** card to return to the full agent list.

---

### Task 3: Explore Agent Map (Homework)

1. In the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++), select **Agents** > **Agent map**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image28.png)

1. In the **Filters** pane, review the **Total agents**, **Agents at risk**, **Agents without owners**, and **Unmanaged agents** cards.

1. Review the map. Under **Cluster by**, **Platform** is selected, so the map groups agents by platform. Find the **Copilot Studio** cluster, which includes the Caldova Procurement Agent.

    >[!Note] You can also group agents by **Tag**, or filter them by status, publisher type, platform, or channel.

---

### Task 4: Review Shadow AI (Homework)

Shadow AI is agentic activity that your organization does not yet understand well enough to govern. Caldova's CISO wants to know which AI apps run on employee devices without approval.

1. In the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++), select **Agents** > **All agents**, and then select the **Shadow AI** tab (1). Review the list of agents and the **Instances** column, and then select **ChatGPT Desktop** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image29.png)

    >[!Note] The **Instances** column shows **0** because no agents are discovered on devices in this environment. Discovery requires devices that are onboarded to Microsoft Defender for Endpoint.

1. On the **Details** tab, review **First used** and **Last detected**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image30.png)

1. Select the **Access** tab, and review the available controls:

    - **Restrict network traffic (Preview)**: Uses Global Secure Access to block traffic from the agent to the websites that you choose.
    - **Block with App Control**: Blocks the agent on managed Windows devices by using an App Control for Business policy that is deployed through Microsoft Intune.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image31.png)

    >[!Important] Do not select **Apply policies**. This task is a review only.

1. Close the pane.

---

### Task 5: Review Agent Management Rules (Homework)

Agent management rules apply governance actions to many agents at once.

1. In the **Microsoft 365 admin center** (+++https://admin.cloud.microsoft+++), select **Agents** > **Settings** (1), and then select **Agent Management Rules** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image32.png)

1. Select **Reassign ownerless agents created with Agent Builder to manager**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image33.png)

1. Review the rule description, action, and conditions. Confirm that **Agents to review** shows **0**, and then close the pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image34.png)

1. Select **Install Microsoft agents**. Review the conditions and the list under **Agents to review**, and then close the pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2001/media/image35.png)

    >[!Important] Do not select **Run**. This rule installs the selected agents for all users in the organization.

---

## Summary

In this lab, you reviewed the Agent 365 overview in the Microsoft 365 admin center. You approved and published the **Caldova Procurement Agent**, reviewed its details, users, knowledge source, and security information, tested the block and unblock controls, and tagged the agent. The agent is now visible, approved, tagged, and available to users.

As homework, you exported the agent inventory, checked for agents without owners, explored Agent map, reviewed shadow AI, and reviewed agent management rules.

In Lab 02, you find the agent's identity in Microsoft Entra and assign an owner to it.
