<!--
lab:
  title: 'Lab 05: Microsoft Defender - Discover and Monitor AI Agents'
  description: In this lab, MOD Administrator checks that security for AI agents is on in Microsoft Defender, connects Microsoft 365 activity data, and reviews the risk and configuration of the Caldova Procurement Agent in the AI agents inventory. As homework, you query the agent's configuration with advanced hunting.
  duration: 10 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Defender
-->

# Lab 05: Microsoft Defender - Discover and Monitor AI Agents

## Introduction

Caldova now controls who can use the **Caldova Procurement Agent**, when its identity is blocked, and which files it can process. The security operations team also needs to see the agent in the tool that it uses every day, Microsoft Defender, so that it can review the agent's risk and investigate suspicious activity.

In this lab, **MOD Administrator** reviews the security for AI settings, connects Microsoft 365 activity data to Microsoft Defender, and reviews the agent in the AI agents inventory.

---

### Objectives

- Review the security for AI settings in Microsoft Defender.
- Connect Microsoft 365 activity data to Microsoft Defender.
- Review the risk and configuration of the Caldova Procurement Agent.
- (Homework) Query the agent's configuration with advanced hunting.

---

## Lab Duration

Estimated time: **10 minutes** in class (Exercises 1 and 2). Complete Exercise 3 as homework.

---

## Prerequisites

- Complete Labs 00 to 04. You started Microsoft Defender provisioning in Lab 00, and it must be complete.

---

## Exercise 1: Set Up Security for AI Agents

### Task 1: Review the Security for AI Settings

1. Open a new browser tab and go to the **Microsoft Defender portal** (+++https://security.microsoft.com+++). Sign in as `admin@<TenantName>` if prompted. If a welcome dialog appears, select **Get started**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image1.png)

1. In the left navigation pane, expand **Setup & configuration** (1), and then select **Settings** (2). If the pane is hidden, select **Show navigation** first.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image2.png)

1. On the **Settings** page, select **Security for AI**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image3.png)

1. On the **Get started** page, confirm that the toggle is set to **Enabled** (1) and that **Agent 365** shows **Done** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image4.png)

    >[!Note] Microsoft Defender turns on security for AI agents automatically when an organization onboards to Agent 365. Do not turn it off.

1. Under **Policies & rules**, select **Real-time protection** (1). Confirm that the **Default** rule is **Enabled** and that its action is **Audit** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image5.png)

    >[!Note] The default rule generates security alerts for risky agent activity, but does not block it. To block risky actions, an organization creates a custom rule. You do not create one in this lab.

1. Select **Prompt evidence collection** (1), and confirm that it is set to **Enabled** (2). This setting adds the suspicious parts of a prompt or response to the security alert.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image6.png)

---

### Task 2: Connect Microsoft 365 Activity Data

The Microsoft 365 connector sends activity data to Microsoft Defender. Without it, alerts and incidents for Copilot Studio agents do not appear in the Microsoft Defender portal.

1. Under **General**, select **Get started**. Next to **Microsoft 365 connector**, select the number **2** icon.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image7.png)

1. On the **Select Microsoft 365 components** page, keep the default selections. Confirm that **Microsoft Entra ID Management events** (1) and **Microsoft 365 activities** (2) are selected, and then select **Connect Microsoft 365** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image8.png)

    >[!Note] The **Microsoft 365 files** option is unavailable because file monitoring is off. You do not need it for this lab.

1. When **Great, Microsoft 365 is connected** appears, select **Done**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image9.png)

1. On the **Get started** page, the connector shows **Pending connection**. Wait a few minutes, and then refresh the page.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image10.png)

1. Confirm that the connector shows **Connected**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image11.png)

---

## Exercise 2: Review the Agent in Microsoft Defender

### Task 1: Open the Agent from the Inventory

1. In the left navigation pane, expand **Assets** (1), and then select **AI agents** (2). On the **Cloud agents** tab, select **Caldova Procurement Agent** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image12.png)

    >[!Note] The number of agents in your environment can be different. If you do not see the agent, enter `Caldova` in the search box.

1. In the agent pane, review the risk level and the details, and then select **Open Agent page**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image13.png)

---

### Task 2: Review the Agent Details and Risk

1. On the **Overview** tab, review the **Details** section (1). Confirm that the platform is **Copilot Studio** and that the status is **Published**.

1. Review the **Dynamic agent risk** section (2). It combines the following levels into one risk level for the agent:

    | Level | What it shows |
    |---|---|
    | **Runtime level** | Security alerts and detections from the agent's activity |
    | **Exposure level** | How open the agent is to attack, based on its configuration |
    | **Blast radius level** | The potential impact if the agent is compromised, based on what it can reach |

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image14.png)

    >[!Note] The risk levels in your environment can be different. The Conditional Access policy that you created in Lab 03 uses the overall risk level of an agent.

1. Review the exposure indicators, the blast radius indicators, and **Top recommendations**. Under **Tools** and **Capabilities**, note that the agent can search files in SharePoint and OneDrive.

---

## Exercise 3: Query the Agent with Advanced Hunting (Homework)

### Task 1: Run a Query on the Agent Configuration (Homework)

The `AgentsInfo` table stores the configuration of each agent over time. In this task, you return the latest record for the Caldova Procurement Agent.

1. Go to the **Microsoft Defender portal** (+++https://security.microsoft.com+++), and sign in as `admin@<TenantName>` if prompted. In the left navigation pane, expand **Investigation & response** (1), expand **Hunting** (2), and then select **Advanced hunting** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image15.png)

1. In the query editor, enter the following query (1), and then select **Run query** (2):

    ```kql
    AgentsInfo
    | summarize arg_max(Timestamp, *) by AgentId
    | where LifecycleStatus != "Deleted"
    | where Name has "Caldova Procurement Agent"
    | project Name, Platform, EntraAgentID, LifecycleStatus, PublishedStatus,
        Availability, Owners, SharedWith, DeclaredDataSources, Permissions,
        LastPublishedDateTime
    ```

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image16.png)

    >[!Note] In a new environment, the `AgentsInfo` table can take up to a day to become available. If the query returns the error **Failed to resolve table or column expression named 'AgentsInfo'**, run it again later.

1. On the **Results** tab, expand the row for the agent. Confirm that **LifecycleStatus** is **Active** and that **PublishedStatus** is **Published**. Then review the **Owners**, **SharedWith**, and **LastPublishedDateTime** values.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2005/media/image17.png)

    >[!Note] The **Owners** value is an ID, not a name. The ID belongs to MOD Administrator, who created the agent. In Lab 02, you assigned Allan Deyoung as an owner of the agent identity in Microsoft Entra, which is a separate setting. Columns that have no data for the agent can be missing from the expanded row.

---

## Summary

In this lab, you reviewed the security for AI settings in Microsoft Defender, connected Microsoft 365 activity data, and reviewed the risk and configuration of the **Caldova Procurement Agent** in the AI agents inventory.

As homework, you used advanced hunting to query the agent's configuration.

You have now completed the Agent 365 labs. You published and governed the agent in the Microsoft 365 admin center, assigned an owner to its identity and blocked high-risk agents in Microsoft Entra, protected its data in Microsoft Purview, and reviewed its security in Microsoft Defender.
