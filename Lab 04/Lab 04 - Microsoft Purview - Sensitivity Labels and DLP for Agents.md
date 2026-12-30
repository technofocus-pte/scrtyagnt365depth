<!--
lab:
  title: 'Lab 04: Microsoft Purview - Sensitivity Labels and DLP for Agents'
  description: In this lab, MOD Administrator applies a sensitivity label to a Caldova supplier contract and creates a data loss prevention (DLP) policy that stops Microsoft Copilot and the Caldova Procurement Agent from processing labeled files. You test the agent as Allan Deyoung before the policy. As homework, you test the agent again and review the audit log.
  duration: 15 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Purview
    - Microsoft 365 Copilot
-->

# Lab 04: Microsoft Purview - Sensitivity Labels and DLP for Agents

## Introduction

The **Caldova Procurement Agent** answers questions from the files in the **Procurement** folder. One of these files is the Fabrikam supplier contract, which contains commercially sensitive prices. Caldova's Chief Information Security Officer (CISO) wants employees to keep using the agent, but the agent must not use the content of confidential contracts in its answers.

In this lab, **MOD Administrator** applies an existing sensitivity label to the contract, and creates a data loss prevention (DLP) policy that stops Copilot and agents from processing files with that label. **Allan Deyoung** tests the agent before and after the policy.

---

### Objectives

- Review the sensitivity labels in the tenant.
- Apply a sensitivity label to the Fabrikam supplier contract.
- Create a DLP policy that restricts Copilot and agents from processing labeled files.
- Test the agent as Allan Deyoung before the DLP policy.
- (Homework) Test the agent again after the DLP policy.
- (Homework) Review the DLP event in Microsoft Purview Audit.

---

## Lab Duration

Estimated time: **15 minutes** in class (Exercises 1 and 2). Complete Exercises 3 and 4 as homework.

>[!Note] A new DLP policy can take up to four hours to take effect in Copilot. For this reason, you create the policy in class and test it as homework.

---

## Prerequisites

- Complete Labs 00 to 03. The **Caldova Procurement Agent** must be published, unblocked, and installed for Allan Deyoung.

---

## Exercise 1: Label the Supplier Contract

### Task 1: Review the Sensitivity Labels

1. Open a new browser tab and go to the **Microsoft Purview portal** (+++https://purview.microsoft.com+++). Sign in as `admin@<TenantName>` if prompted.

1. In the left navigation pane, select **Solutions** (1), and then select **Information Protection** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image1.png)

1. In the left menu, select **Sensitivity labels** (1). Under the **Confidential** label group, select the **Anyone (unrestricted)** label (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image2.png)

1. Review the label settings. Confirm that **Access control** is set to **None**, and then close the pane.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image3.png)

    >[!Note] This label marks a file as confidential but does not encrypt it. This way, you can see the effect of the DLP policy on its own.

    >[!Important] Do not edit or delete the existing labels.

---

### Task 2: Apply the Label to the Contract

1. Open a new browser tab and go to the **SharePoint** site (`https://[TenantPrefix].sharepoint.com`). On the navigation bar, select **Documents**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image4.png)

1. Select the **Procurement** folder.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image5.png)

1. Next to `Caldova_Supplier_Contract_Fabrikam.docx`, select the ellipsis (**...**).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image6.png)

1. Select **Open** (1), and then select **Open in browser** (2). The contract opens in Word for the web.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image7.png)

1. On the **Home** tab, select the **Sensitivity** icon (1). Select **Confidential** (2), and then select **Anyone (unrestricted)** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image8.png)

1. Point to the shield icon next to the file name. Confirm that the label is **Confidential\Anyone (unrestricted)**, and then close the browser tab. Do not label the other two files.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image9.png)

---

### Task 3: Test the Agent Before the DLP Policy

1. Open an **InPrivate** or **Incognito** browser window and go to **Microsoft 365 Copilot** (+++https://copilot.cloud.microsoft+++). Sign in as `AllanD@<TenantName>`.

1. In the left navigation pane, select **Agents** (1), and then select **Caldova Procurement Agent** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image10.png)

1. Enter the following prompt (1), and then select **Send** (2):

    `What is the unit price of CDV-118 in the Fabrikam supplier contract?`

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image11.png)

1. Confirm that the agent returns the price from the contract, 1,840 USD per kilogram. The label alone does not stop the agent from using the file.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image12.png)

    >[!Note] The wording of the response can be different.

1. Close Allan Deyoung's browser window.

---

## Exercise 2: Create a DLP Policy for Copilot and Agents

### Task 1: Create the Policy

1. Return to the **Microsoft Purview portal** (+++https://purview.microsoft.com+++). In the left navigation pane, select **Solutions** (1), and then select **Data Loss Prevention** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image13.png)

1. In the left menu, select **Policies** (1), and then select **+ Create policy** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image14.png)

    >[!Important] Do not edit or delete the existing policies.

1. In the **What info do you want to protect?** dialog, select **Enterprise applications & devices**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image15.png)

1. Under **Categories**, select **Custom** (1). Under **Regulations**, select **Custom policy** (2), and then select **Next** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image16.png)

1. On the **Name your DLP policy** page, enter the following details, and then select **Next** (3):

    - **Name** (1): `Caldova - Block Procurement Data in Copilot`
    - **Description** (2): `Prevents Copilot and agents from processing files with the Confidential/Anyone (unrestricted) label.`

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image17.png)

1. On the **Assign admin units** page, keep **Full directory**, and then select **Next**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image18.png)

1. On the **Choose where to apply the policy** page, select **Microsoft Copilot, Copilot Chat, and Copilot Cowork** (1). The other locations become unavailable. Select **Next** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image19.png)

    >[!Note] This location also covers agents that are built in Copilot Studio, when they use SharePoint as a knowledge source and run in Microsoft 365 Copilot or Microsoft Teams.

1. On the **Define policy settings** page, confirm that **Create or customize advanced DLP rules** is selected (1), and then select **Next** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image20.png)

1. On the **Customize advanced DLP rules** page, select **+ Create rule**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image21.png)

---

### Task 2: Create the Rule

1. In the **Name** box, enter `Block labeled procurement files` (1). Under **Conditions**, select **+ Add condition** (2), and then select **Content contains** (3).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image22.png)

1. Under **Content contains**, select **Add** (1), and then select **Sensitivity labels** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image23.png)

1. In the **Sensitivity labels** pane, select **Anyone (unrestricted)** with the publisher **Confidential/Anyone (unrestricted)** (1), and then select **Add** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image24.png)

    >[!Important] The list shows two labels with the name **Anyone (unrestricted)**. Do not select the one with the publisher **General/Anyone (unrestricted)**.

1. Under **Actions**, select **+ Add an action** (1), and then select **Restrict Copilot from processing content** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image25.png)

1. Under the action, select **Accessing knowledge sources**. Keep the setting **Block**, and then select **Save**.

1. Confirm that the rule shows the **Confidential/Anyone (unrestricted)** label and the action **Restrict accessing knowledge sources** (1), and then select **Next** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image26.png)

1. On the **Policy mode** page, select **Turn the policy on immediately** (1), and then select **Next** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image27.png)

    >[!Note] In production, run the policy in simulation mode first to review its effect on users.

1. On the **Review and finish** page, review the settings, and then select **Submit**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image28.png)

1. On the **New policy created** page, select **Done**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image29.png)

---

## Exercise 3: Test the DLP Policy (Homework)

Start this exercise at least four hours after you create the policy.

### Task 1: Test the Agent as Allan Deyoung (Homework)

1. Open an **InPrivate** or **Incognito** browser window and go to **Microsoft 365 Copilot** (+++https://copilot.cloud.microsoft+++). Sign in as `AllanD@<TenantName>`.

1. Select **Agents** > **Caldova Procurement Agent** to start a new chat, and enter the following prompt:

    `What is the unit price of CDV-118 in the Fabrikam supplier contract?`

1. Review the response. When the policy is active, the agent does not return the price. It can still show a link to the contract.

    <!-- Pending screenshot: ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image30.png) -->

    >[!Note] If the agent still returns the price, the policy is not active yet. Try again later in a new chat.

1. Enter the following prompt:

    `Who approves a purchase of 50,000 USD?`

1. Confirm that the agent still answers from the procurement policy. That file does not have the label, so the DLP policy does not restrict it.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image31.png)

1. Close Allan Deyoung's browser window.

---

## Exercise 4: Review the DLP Event (Homework)

Start this exercise after the test in Exercise 3 shows that the policy is active.

### Task 1: Search the Audit Log (Homework)

1. Go to the **Microsoft Purview portal** (+++https://purview.microsoft.com+++), and sign in as `admin@<TenantName>` if prompted. Select **Solutions** (1), and then select **Audit** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image32.png)

1. Set the start date to yesterday and the end date to today (1). Under **Activities - friendly names**, select **Matched DLP rule** (2), and then select **Search** (3).

    <!-- Pending screenshot: ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image33.png) -->

1. When the search status is **Completed**, select the search to open the results. Look for an entry for Allan Deyoung, and review its details.

    <!-- Pending screenshot: ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2004/media/image34.png) -->

    >[!Note] Audit events can take time to appear. If there are no results, run the search again later.

---

## Summary

In this lab, you applied a sensitivity label to the Fabrikam supplier contract and confirmed that the label alone does not stop the **Caldova Procurement Agent** from using the file. You then created the **Caldova - Block Procurement Data in Copilot** DLP policy, which restricts Copilot and agents from processing files with that label.

As homework, you tested the agent again as Allan Deyoung and reviewed the DLP event in Microsoft Purview Audit.

In Lab 05, you use Microsoft Defender to monitor the agent.
