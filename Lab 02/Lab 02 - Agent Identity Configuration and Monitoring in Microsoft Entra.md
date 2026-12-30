<!--
lab:
  title: 'Lab 02: Agent Identity Configuration and Monitoring in Microsoft Entra'
  description: In this lab, MOD Administrator locates the Caldova Procurement Agent identity in the Microsoft Entra admin center, reviews its details and access, and assigns an owner. As homework, you disable and re-enable the identity, and review its audit and sign-in logs.
  duration: 5 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Entra
-->

# Lab 02: Agent Identity Configuration and Monitoring in Microsoft Entra

## Introduction

In Lab 01, Caldova's administrator approved the **Caldova Procurement Agent** and confirmed that it is visible in the agent registry. However, the **Owner** field was empty, and no one has verified what access the agent's identity has.

Copilot Studio automatically created an agent identity in Microsoft Entra for the agent. You can govern this identity like other identities in the tenant, with owners, sponsors, permissions, logs, and Conditional Access policies.

In this lab, **MOD Administrator** finds the agent identity, reviews its access, and assigns **Allan Deyoung** as its owner.

---

### Objectives

- Locate the Caldova Procurement Agent identity in the Microsoft Entra admin center.
- Review the identity's status, blueprint, sponsors, permissions, and Microsoft Entra roles.
- Assign an owner to the agent identity.
- (Homework) Disable and re-enable the agent identity, and verify the effect on a user.
- (Homework) Review the audit logs and sign-in logs of the agent identity.

---

## Lab Duration

Estimated time: **5 minutes** in class (Exercise 1). Complete Exercise 2 as homework.

---

## Prerequisites

- Complete Lab 01. The **Caldova Procurement Agent** must be published, unblocked, and installed for Allan Deyoung.

---

## Exercise 1: Review the Agent Identity and Assign an Owner

### Task 1: Locate the Agent Identity

1. Open a new browser tab and go to the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++). Sign in as `admin@<TenantName>` if prompted.

1. In the left navigation pane, under **Entra ID**, select **Agents** (1), and then select **Agent identities** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image1.png)

1. In the list, confirm that the status of **Caldova Procurement Agent (Microsoft Copilot Studio)** is **Active**, and then select the agent identity.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image2.png)

    >[!Note] The suffix **(Microsoft Copilot Studio)** shows the platform that created the identity. If the identity is not listed, wait five minutes, and then select **Refresh**.

---

### Task 2: Review the Agent Identity

1. In the Microsoft Entra admin center, on the **Overview** page of the agent identity, review the following details:

    - **Status**: Confirm that it shows **Active**.
    - **Sponsors**: Confirm that **MOD Administrator**, the account that created the agent, is listed.
    - **Owners**: No owner is assigned.
    - **Agent blueprint**: The parent definition that the agent identity was created from.
    - **Object ID**: The unique identifier of the agent identity. It matches the **Entra agent ID** that you saw in the Microsoft 365 admin center in Lab 01.

1. Under **Agent identity's access**, confirm that **Permissions** and **Entra roles** both show **0**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image3.png)

    >[!Note] An agent identity should have only the access that it needs. The agent reads the Procurement folder with the access of the user who asks the question, so its identity does not need a Microsoft Entra role.

---

### Task 3: Assign an Owner

1. In the left menu of the agent identity, under **Access**, select **Owners and sponsors**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image4.png)

1. Select **+ Add** (1), and then select **Add owner** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image5.png)

1. In the **Add owner** pane, select the checkbox next to **Allan Deyoung** (1), and then select **Select** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image6.png)

1. In the left menu, select **Overview**. Confirm that **Owners** shows **Allan Deyoung**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image7.png)

    >[!Note] Owners are technical administrators of the agent identity. They can change its configuration, and disable and re-enable it. Sponsors are accountable for the agent's business purpose and lifecycle decisions. Sponsors can disable an agent identity, but they can't re-enable it.

---

## Exercise 2: Test Lifecycle Controls and Review Logs (Homework)

### Task 1: Confirm That the Agent Works (Homework)

1. Open an **InPrivate** or **Incognito** browser window and go to **Microsoft 365 Copilot** (+++https://copilot.cloud.microsoft+++). Sign in as `AllanD@<TenantName>`. If prompted, set up multifactor authentication.

1. In the left navigation pane, point to **Agents** (1), and then select **Caldova Procurement Agent** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image8.png)

1. Enter the following prompt (1), and then select **Send** (2):

    `Who approves an order of 50,000 USD?`

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image9.png)

1. Confirm that the agent answers **VP of Procurement** and cites the **Caldova Procurement Policy**. Keep this window open.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image10.png)

    >[!Note] The wording of the answer can vary.

---

### Task 2: Disable the Agent Identity (Homework)

Caldova's security team wants to know that they can quarantine an agent from Microsoft Entra.

1. Return to the **MOD Administrator** browser window and go to the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++). Select **Entra ID** > **Agents** > **Agent identities**, and then select **Caldova Procurement Agent (Microsoft Copilot Studio)**.

1. On the **Overview** page, select **Disable**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image11.png)

1. Read the message, and then select **Disable** to confirm.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image12.png)

1. Confirm that **Status** shows **Disabled**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image13.png)

    >[!Note] A disabled agent identity can't be issued tokens, and users can't access the agent.

1. Return to Allan Deyoung's Microsoft 365 Copilot window. In the same chat, enter the following prompt:

    `Who approves an order less than 50,000 USD?`

1. Confirm that the agent does not answer, and that the message **You don't have access to this agent** appears.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image14.png)

    >[!Note] The change can take a few minutes. If the agent still answers, wait five minutes, and then try again.

---

### Task 3: Re-enable the Agent Identity (Homework)

1. Return to the **MOD Administrator** browser window. In the Microsoft Entra admin center, on the **Overview** page of the agent identity, select **Enable**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image15.png)

1. Read the message, and then select **Enable** to confirm. Confirm that **Status** shows **Active**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image16.png)

1. Return to Allan Deyoung's Microsoft 365 Copilot window. Select **Agents** > **Caldova Procurement Agent** to start a new chat, and enter the following prompt:

    `Who approves an order less than 50,000 USD?`

1. Confirm that the agent answers again.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image17.png)

    >[!Important] Leave the agent identity enabled. You use the agent in the labs that follow.

1. Close Allan Deyoung's browser window.

---

### Task 4: Review the Agent Identity Logs (Homework)

1. In the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++), open the **Caldova Procurement Agent (Microsoft Copilot Studio)** agent identity. In the left menu, under **Activity**, select **Audit logs** (1).

1. Review the **Activity** column, and find the following entries:

    - **Add owner to service principal**: You assigned an owner.
    - **Update service principal**: The identity's settings changed, such as when you disabled and enabled it.

    >[!Note] Microsoft Entra records agent activity under the base identity type. For this reason, activity names refer to a **service principal** instead of an agent identity.

1. Select the date of the most recent **Update service principal** entry (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image18.png)

1. In the **Audit Log Details** pane, find **User Principal Name** under **Initiated by (actor)**, and confirm that **MOD Administrator** made the change. Then close the pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2002/media/image19.png)

1. In the left menu, select **Sign-in logs**, and review any sign-in events for the agent identity.

    >[!Note] New events can take a few minutes to appear. The list can be empty if the agent has not signed in with its own identity.

---

## Summary

In this lab, you located the **Caldova Procurement Agent** identity in the Microsoft Entra admin center, reviewed its status, blueprint, permissions, and roles, and assigned **Allan Deyoung** as its owner. The agent identity now has an accountable owner.

As homework, you disabled and re-enabled the agent identity, verified the effect as a user, and reviewed the identity's audit and sign-in logs.

In Lab 03, you create a Conditional Access policy that blocks high-risk agents.
