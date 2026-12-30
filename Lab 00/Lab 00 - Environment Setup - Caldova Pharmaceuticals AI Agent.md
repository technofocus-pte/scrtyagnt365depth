<!--
lab:
  title: 'Lab 00: Environment Setup — Caldova Pharmaceuticals AI Agent'
  description: In this lab, MOD Administrator prepares the Caldova Pharmaceuticals environment. You sign in and set up multifactor authentication, start Microsoft Defender provisioning, upload the Caldova procurement documents to SharePoint, and create, publish, and submit the Caldova Procurement Agent that you manage, govern, and secure in Labs 01 through 05.
  duration: 20 minutes
  level: 300
  islab: true
  primarytopics:
    - Microsoft Agent 365
    - Microsoft Copilot
    - Microsoft Entra
    - Microsoft Copilot Studio
-->

# Lab 00: Environment Setup — Caldova Pharmaceuticals AI Agent

## Introduction

**Caldova Pharmaceuticals** is a global pharmaceutical company that is modernizing manufacturing, supply chain, and procurement with AI to bring medicines to market faster. A sudden manufacturing capacity gap now threatens continuity for its customers, so the Procurement team needs quick answers about suppliers, contracts, and invoices.

In this lab, **MOD Administrator** creates the **Caldova Procurement Agent** in Microsoft Copilot Studio and connects it to Caldova procurement documents in SharePoint. You use this one agent in every lab that follows.

---

>[!Note] In a real-world environment, these responsibilities are distributed across multiple personas, such as developers, IT administrators, security administrators, and compliance officers. Each persona operates with scoped permissions aligned to the principles of least privilege and Zero Trust. Due to time and environment constraints, this lab does not replicate that separation of duties. All setup and configuration tasks are performed by MOD Administrator, who holds the Global Administrator role.

>[!Note] The lab tenant displays the organization name **Contoso** and contains some prepopulated content. Do not change or delete this content.

---

### Objectives

- Sign in as MOD Administrator and set up multifactor authentication.
- Start Microsoft Defender provisioning.
- Upload the Caldova procurement documents to SharePoint.
- Create the Caldova Procurement Agent and connect it to its SharePoint knowledge source.
- Publish the agent to Microsoft Teams and Microsoft Copilot, and submit it for admin approval.

---

## Lab Duration

Estimated time: **20 minutes**

---

## Placeholders used in the labs

Find these values on the **Resources** tab of your lab environment.

| Placeholder | Replace with | Used for |
|---|---|---|
| `<TenantName>` | The domain after the @ sign in your lab user name | Sign-in names, such as `admin@<TenantName>` |
| `[TenantPrefix]` | The first part of that domain, before `.onmicrosoft.com` | SharePoint URLs |

---

## Exercise 1: Prepare the Environment

### Task 1: Sign In and Set Up Multifactor Authentication

1. Open a browser and go to the **Microsoft Entra admin center** (+++https://entra.microsoft.com+++).

1. On the sign-in page, enter `admin@<TenantName>` and the password from the **Resources** tab of your lab environment.

1. If prompted with a **Keep your account secure** window, select **Next**.

1. Follow the on-screen prompts to set up the Microsoft Authenticator app.

    >[!Note] On your mobile device, open the Authenticator app, select **+** in the top-right corner, select **Work or school account**, and then select **Scan a QR code**. Scan the QR code displayed on screen.

1. Complete all remaining prompts to finish the Authenticator setup.

1. If asked **Stay signed in?**, select **Yes**.

---

### Task 2: Start Microsoft Defender Provisioning

1. Open a new browser tab and go to the **Microsoft Defender portal** (+++https://security.microsoft.com+++).

1. If the message **Hang on! We're preparing new spaces for your data and connecting them** appears, leave this tab open and continue with the next task.

    >[!Note] Provisioning takes a few minutes, and data can take a few hours to appear. You return to this portal in a later lab.

---

### Task 3: Upload the Caldova Procurement Documents to SharePoint

1. Open a new browser tab and go to the **SharePoint** Communication site (`https://[TenantPrefix].sharepoint.com`).

1. On the **Communication site**, select **Documents**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image1.png)

1. Select **Create or upload** (1), and then select **Folder** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image2.png)

1. Enter `Procurement` as the folder name (1), and then select **Create** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image3.png)

1. Open the **Procurement** folder. Select **Create or upload** (1), and then select **Files upload** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image4.png)

1. In the file picker, navigate to the **Lab Files** > **Procurement** folder on your lab VM desktop.

1. Select the following files, and then select **Open** to upload them:

    | Filename | Contains |
    |---|---|
    | `Caldova_Procurement_Policy.docx` | Approval limits and supplier onboarding rules. No sensitive data. |
    | `Caldova_Supplier_Contract_Fabrikam.docx` | Supplier pricing, rebate, and contract terms. Marked Confidential. |
    | `Caldova_Supplier_Invoice_Log.xlsx` | Supplier invoices with amounts and IBANs. |

1. Confirm that all three files appear in the **Procurement** folder.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image5.png)

---

## Exercise 2: Create the Caldova Procurement Agent

### Task 1: Create the Agent

1. Open a new browser tab and go to **Microsoft Copilot Studio** (+++https://copilotstudio.microsoft.com+++). Sign in with **MOD Administrator** credentials if prompted.

1. On the home page, select the three dots (**…**) at the bottom of the side bar (1), and then select **Open classic experience** (2).

    >[!Note] This opens the home page for agents powered by the standard harness. All labs in this course use the standard harness. The classic experience applies to your current Copilot Studio session only.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image6.png)

1. In the top-right corner, select the environment switcher (1), and then select **AB650-AgentID-Developer** (2).

    >[!Important] If Copilot Studio does not load or does not show the environment switcher, follow these steps.
    >
    > Open the **Power Platform admin center** (+++https://admin.powerplatform.microsoft.com+++). Select **Manage** > **Environments** > **AB650-AgentID-Developer** and copy the value of the **Environment ID**.
    >
    > Navigate back to the Copilot Studio tab and open `https://copilotstudio.microsoft.com/environments/<EnvironmentID>` (replacing `<EnvironmentID>` with the value copied above).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image7.png)

1. If the **Welcome to Microsoft Copilot Studio** window appears, select **Get Started**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image8.png)

1. On the **Home** page, under **Start building from scratch**, select **Agent**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image9.png)

1. Enter `Caldova Procurement Agent` as the name (1), and then select **Create** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image10.png)

1. Wait until **Agent status** no longer shows **Setting up...**. You can't edit or publish the agent until setup finishes.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image11.png)

1. If the **Get started** tour appears, close it (1). In the **Details** section, select **Edit** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image12.png)

1. In the **Description** field, enter `An AI assistant that helps Caldova employees find procurement policy, supplier contract, and invoice information.` (1) Then select **Save** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image13.png)

1. In the **Instructions** section, select **Edit**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image14.png)

1. Enter the following instructions (1), and then select **Save** (2).

    `You are the Caldova Procurement Agent. Answer questions using only the information available in the Caldova procurement knowledge source. Do not speculate or provide information outside the knowledge source. Always respond professionally.`

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image15.png)

1. Confirm that the description and instructions are saved.

    >[!Note] If **Agent status** shows **1 Warning**, continue with the next task.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image16.png)

---

### Task 2: Add the SharePoint Knowledge Source

1. On the **Overview** page, in the **Knowledge** section, select **Add knowledge**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image17.png)

1. In the **Add knowledge** dialog, under **Featured**, select **SharePoint**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image18.png)

1. Enter the following URL (1), and then select **Add** (2).

    `https://[TenantPrefix].sharepoint.com/Shared%20Documents/procurement`

    >[!Note] Replace `[TenantPrefix]` with your tenant prefix. The agent searches only this folder and its subfolders. It returns only content that the signed-in user has permission to access.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image19.png)

1. Confirm that the **Procurement** source is listed, and then select **Add to agent**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image20.png)

---

### Task 3: Publish the Agent and Submit It for Approval

1. In the **Knowledge** section, confirm that **Procurement** shows **Ready**. In the top-right corner of the agent page, select **Publish**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image21.png)

1. In the **Publish this agent** dialog, select **Publish**. Wait for publishing to finish.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image22.png)

1. On the top menu bar, select **+3** (1), and then select **Channels** (2). If **Channels** is already visible on the menu bar, select it directly.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image23.png)

1. Under **Microsoft channels**, select **Microsoft 365 and Microsoft Teams**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image24.png)

1. Make sure that **Make agent available in Microsoft 365 Copilot** is selected (1), and then select **Add channel** (2).

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image25.png)

1. When **The channel was added** appears, select **Availability options**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image26.png)

1. Under **Show in the store**, select **Show to everyone in my org**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image27.png)

1. Review the requirements, and then select **Submit to org catalog**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image28.png)

1. In the **Give everyone access to this agent?** dialog, select **Yes**.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image29.png)

1. Confirm that the submission status shows **Waiting for approval**, and then close the panel. You approve the agent in Lab 01.

    ![](https://raw.githubusercontent.com/technofocus-pte/scrtyagnt365depth/refs/heads/main/Lab%2000/media/image30.png)

---

## Summary

In this lab, you signed in as MOD Administrator, set up multifactor authentication, and started Microsoft Defender provisioning. You uploaded three Caldova procurement documents to SharePoint. You then created the **Caldova Procurement Agent**, connected it to the **Procurement** folder, published it to Microsoft Teams and Microsoft Copilot, and submitted it for admin approval. The agent is now ready for you to manage, govern, and secure in Labs 01 through 05.
