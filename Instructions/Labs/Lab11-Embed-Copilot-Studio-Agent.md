---
lab:
    title: 'Build and evaluate a Copilot Studio agent for Contoso service managers'
    description: 'Create a Microsoft Copilot harness agent grounded on Work Order data, add suggested prompts and an escalation skill, and optionally build a Plan Comparison Assistant as a bonus task'
    duration: '45 minutes'
    level: 400
    islab: true
---

# Build and evaluate a Copilot Studio agent for Contoso service managers

In this exercise, you build a service assistant powered by the **Microsoft Copilot harness** and grounded in Work Order data. As a bonus task, you can create a Plan Comparison Assistant to help you compare your Lab 2 plan with the solution you built.

This exercise should take approximately **45** minutes to complete.

## Scenario

Contoso service managers need to find open Work Orders, review priorities and technician assignments, and prepare escalations. Your first agent answers questions using Dataverse records and uses a skill to provide an escalation checklist. The skill provides guidance only. It doesn't update records or notify anyone.

You also inspect the plan-generated solution and your Contoso solution in Power Apps. In the bonus task, a second agent helps you compare your observations. Dataverse knowledge provides record context, not a complete inventory of your plan, apps, flows, or security configuration.

> **Important:**
> This lab uses the new Microsoft Copilot harness experience with **Build**, **Preview**, **Evaluate**, and **Monitor** tabs. Don't switch to Classic Experience. You test both agents in **Preview** without publishing or embedding them in an app. Your **Dev One** environment must have Copilot Credits available for creating and testing agents. If the required experience, permissions, or capacity isn't available, ask your instructor before continuing.

## Task 1: Open Copilot Studio and check your environment

1. Open [** Microsoft Copilot Studio**](https://copilotstudio.microsoft.com/) at `https://copilotstudio.microsoft.com/` and sign in with the work or school account provided for your lab.

1. Confirm you are in your **Dev One** environment.

1. In a separate tab, open [**Power Apps**](https://make.powerapps.com/), select the same environment, and open **Solutions** > **Contoso Field Services**.

1. In another tab, open the [**Power Platform admin center**](https://admin.powerplatform.microsoft.com/) at `https://admin.powerplatform.microsoft.com/`. Select **Manage** > **Environments** > **Dev One**, and then select **Settings** > **Product** > **Features**.

1. Under **Dataverse search**, make sure **Turn on search indexing to support Dataverse intelligence (Work IQ) in AI and agent experiences** and **Show global search bar in all model driven apps and turn on search indexing to support search-only experiences** are both selected. Select **Save** if you made any changes.

1. Return to the **Contoso Field Services** solution in Power Apps. Open **Objects** > **Tables** > **Work Order** (`contoso_workorder`). Open the table properties and, under **Advanced options**, turn on **Appear in search results** and **Track changes** if they aren't already on. Save the table.

1. In the **Work Order** table, select **Views** and open **Quick Find Active Work Orders**. Under **Find by**, select **Edit find table columns** and add **Customer Name**, **Issue Description**, **Priority**, **Request Status**, and **Assigned Technician** if they aren't already included. Apply the changes, and then save and publish the view.

1. Allow time for the search index to update before testing the agent. If the table or records aren't available after indexing, ask your instructor to check the search configuration and your permissions.

1. Open the **Contoso Service Management** app and inspect the Work Order records. Note a few customer names, priorities, request statuses, and technician assignments so you can check the agent's answers later.

1. If there are no records, create a few sample Work Orders in the app. Include different priorities and request statuses, and leave one without an assigned technician. Keep this Power Apps tab open.

> **Note:**
> Dataverse knowledge requires Dataverse search, Microsoft authentication, and permission to read the selected tables. If a table isn't available, ask your instructor to check these prerequisites. Don't use anonymous authentication as a workaround for access to business data.

## Task 2: Create and configure the service agent

1. Return to **Copilot Studio**. Select **Agents** in the side pane, and then select **New agent**.

1. Confirm the agent opens on the **Build** tab in the Microsoft Copilot harness experience.

1. In the name field, enter `Contoso Service Assistant`.

1. In **Instructions**, enter:

    ```text
    You are a service management assistant for Contoso Field Services.
    Help service managers find information in the connected Work Order knowledge source.
    Be concise and professional. Include the customer name, priority, and request status when those values are available.
    Use the connected data for factual claims about Work Orders. If you can't retrieve the information, say so instead of inventing records or values.
    Ask for the customer or Work Order reference when a request is ambiguous.
    Use the work-order-escalation skill when the user asks for escalation guidance.
    You provide read-only assistance. Don't claim that you updated a record, notified a person, or completed an escalation.
    ```

1. Select the **Save** icon, which looks like a small disk. The button doesn't display the word **Save**.

> **Note:**
> Configure the name and instructions on **Build**. You don't need a separate agent **Description** field or an **Overview** tab.

## Task 3: Ground the agent on the Work Order table

Grounding connects the agent to your business data. It helps the agent answer record-based questions, but doesn't guarantee correct or complete answers.

1. In the agent designer toolbar, select the **three dots (...)** > **Settings**.

1. Select **Safety & access**. If **Authentication** isn't already set to **Authenticate with Microsoft**, change it and select **Done**. If it's already selected, no change is needed and **Done** is grayed out.

1. On **Build**, select the **plus sign (+)** in the **Knowledge** section.

1. Select **Dataverse**, then search for and select **Work Order** (`contoso_workorder`).

1. Select **Add to agent** and save the agent.

> **Note:**
> If Dataverse isn't offered or the table is missing, ask your instructor to check Dataverse search, table search configuration, your permissions, and source availability. If the source shows a readiness status, wait until it's ready before testing. Verify answers against the records you can access in Power Apps.

## Task 4: Configure suggested prompts

Suggested prompts give users examples of questions they can ask. You'll also use them to test the agent.

1. In the agent designer toolbar, select the **three dots (...)** > **Settings**.

1. Select **Greeting & prompts**.

1. Under **Suggested prompts**, select **Add a suggested prompt**. Add the following prompts, using the titles where a title field is provided:

    | Title | Prompt |
    |---|---|
    | Open Work Orders | `Show me examples of open Work Orders, including customer name and priority.` |
    | Critical requests | `Find Work Orders with Critical priority and show their request status.` |
    | Unassigned Work Orders | `Find Work Orders without an assigned technician.` |
    | Escalation guidance | `Help me prepare to escalate a Work Order.` |

1. Select **Done**.

> **Note:**
> You'll try these suggested prompts when you test the agent in Task 6.

## Task 5: Create an escalation skill

A skill gives the agent reusable instructions for a specific task. Unlike the standard harness's topic canvas, it doesn't define a fixed sequence of message nodes. You'll create a skill that guides a manager through an escalation checklist without changing any data.

1. On **Build**, select **Skills** in the components panel.

1. Select **Create from blank** in **Add skill**.

1. For **Name**, enter `work-order-escalation`.

1. For **Description**, enter:

    ```text
    Guide a Contoso service manager through preparing a Work Order escalation. Use when the user asks to escalate a Work Order or requests an escalation checklist.
    ```

1. In **Instructions**, enter:

    ```markdown
    # Work Order escalation guidance

    1. Ask which Work Order the manager wants to escalate if the customer or Work Order reference is missing. Don't choose a record for the manager.
    2. Use available Work Order knowledge to help review the record. Distinguish retrieved facts from details supplied by the manager. If data isn't available, ask the manager to check the record in Power Apps.
    3. Present this checklist:
       - Confirm the customer name and issue description.
       - Confirm that Priority is Critical or High.
       - Identify the assigned technician, or include a request for assignment.
       - Identify the service lead who needs to be notified.
    4. Identify missing information without inventing values. If the priority isn't Critical or High, explain that the manager should review it before following this escalation checklist.
    5. Tell the manager to update missing information in the model-driven app and contact the technician and service lead through their normal process.
    6. End by stating that you provided guidance only. You haven't changed a Work Order, contacted anyone, or completed the escalation.
    ```

1. Select **Create**. The skill is added to the agent. No additional save is needed.

> **Note:**
> This skill guides the agent's response. It isn't an authorization control or an automated escalation workflow. A real record update or notification requires a configured tool with appropriate permissions. You don't add an action tool in this lab.

## Task 6: Test and refine the service agent

Use **Preview** to check the agent's data retrieval and escalation guidance.

1. Select the **Preview** tab.

1. Try the four prompts from Task 4. For the data questions, compare the answers with the records in your Power Apps tab. Don't assume a retrieved list contains every matching record.

1. With **Debug mode** on, inspect the activity trace for the knowledge sources and skill used. Confirm that record-based answers use the Work Order source and that escalation guidance uses `work-order-escalation`.

1. Start a new conversation and enter `I need to escalate this`. Confirm that the agent asks which Work Order you mean rather than selecting one or claiming success. Provide a customer name or reference from your sample records and review the checklist.

1. Ask about a customer or Work Order reference that doesn't exist in your sample data. Confirm that the agent acknowledges missing information rather than inventing a record.

1. Turn **Debug mode** off to review the end-user view. Confirm that the answer remains understandable without the debugging details and doesn't claim to have changed data or notified anyone.

1. If a check fails, return to **Build**, refine the instructions, knowledge description, or skill, save, and retest in a new conversation. Use response feedback to record issues, but don't treat feedback alone as a configuration fix.

> **Note:**
> **Preview** is for interactive testing. **Evaluate** supports repeatable test sets. This lab uses manual checks in Preview and doesn't require an automated evaluation run or publishing.

## Task 7: Inspect the plan and the solution you built

In Lab 2, Plans generated a proposed solution. The generated tables and other components can vary. Inspect your actual results instead of assuming everyone has Account, Field Technician, and Service Request tables.

1. In **Power Apps**, select **Solutions** and open the solution you created with Plans in Lab 2. If you're unsure which one it is, ask your instructor.

1. Select **Objects** and inspect the tables. Open the relevant tables to review their columns and relationships. Also check which apps, cloud flows, and security roles are present.

1. In a second Power Apps tab, inspect the **Contoso Field Services** solution. Compare its **Work Order** table and the other components you built with the Lab 2 solution.

1. Write a short comparison in this format, replacing the placeholders with your observations:

    ```text
    Lab 2 plan-generated solution:
    - Table names:
    - Relevant columns and relationships:
    - Apps, cloud flows, and security roles observed:

    Contoso solution built during the course:
    - Work Order columns and relationships:
    - Apps, cloud flows, and security roles observed:

    Details I haven't verified:
    ```

1. Keep the table display names and your notes available if you choose to complete the bonus task. Include only lab information, not credentials or sensitive data.

## Task 8 (Bonus): Create a Plan Comparison Assistant

This task is optional. If you skip it, continue to **Verify your work**.

Your second agent combines your verified observations with available record context. Connecting a table doesn't give the agent access to the original plan or the complete solution definition.

### Create the agent

1. Return to **Copilot Studio**, select **Agents** > **New agent**, and confirm the **Build** tab is active in the Microsoft Copilot harness experience.

1. Enter `Plan Comparison Assistant` in the name field.

1. In **Instructions**, enter:

    ```text
    Help a student compare the solution generated from their Lab 2 plan with the Contoso solution they built during the course.
    Ask the student to supply their inspection notes before comparing solution architecture.
    Treat those notes as student-provided observations, not as an independently verified solution inventory.
    Use connected Dataverse knowledge only for available record context. Don't claim that it gives you the original plan, all table definitions, apps, flows, or security roles.
    Frame comparisons as "plan-generated solution" versus "solution built during the course."
    Separate observations from recommendations. Identify missing evidence and suggest what the student should inspect in Power Apps.
    Don't invent tables, columns, relationships, records, or solution components.
    ```

1. Select the **Save** icon, which looks like a small disk. The button doesn't display the word **Save**.

1. Open the toolbar's **three dots (...)** > **Settings** > **Safety & access**. If **Authentication** isn't already set to **Authenticate with Microsoft**, change it and select **Done**. If it's already selected, no change is needed and **Done** is grayed out.

### Add knowledge and compare

1. On **Build**, select the **plus sign (+)** in the **Knowledge** section, and then select **Dataverse**.

1. Select the relevant tables you identified in the Lab 2 solution, and then select **Add to agent**.

1. Select the **plus sign (+)** in the **Knowledge** section again, select **Dataverse**, and add the **Work Order** table (`contoso_workorder`) as another knowledge source by selecting **Add to agent**. No additional save is needed.

1. Select **Preview** and paste your inspection notes from Task 7. Ask:

    ```text
    Using these inspection notes, compare the plan-generated solution with the solution I built during the course. Identify one similarity, one difference, and one question I should investigate. Distinguish my observations from any record context you retrieve.
    ```

1. Ask a follow-up question about a column or relationship you recorded in your notes. Then ask about a component you haven't described, such as a security role. Check that the agent identifies missing evidence instead of inventing a definition.

1. Review the sources in the activity trace and verify the comparison against Power Apps. Record one useful observation and any unsupported claim. If needed, refine the instructions and retest.

> **Note:**
> Empty plan-generated tables might provide little record context. The architectural comparison relies on your inspection notes. If a table isn't available as knowledge, ask your instructor to check search and access configuration rather than substituting an unrelated table.

### Reflect and share out

Use your Power Apps inspection notes and the comparison agent's responses. You remain responsible for checking the evidence.

1. Review your notes and check any unsupported claims against the actual solutions. For example:
    - Did the plan generate a dedicated technician table, while your Work Order uses a lookup to the User table?
    - Did the plan relate requests to an Account table, while your Work Order stores a customer name?
    - Which columns overlap, and which exist only in one solution?
    - Which apps, flows, or security roles did you observe rather than infer?

1. Identify **one similarity**, **one difference**, and **one thing you built beyond the plan**, such as the escalation skill, a dashboard, or a security role.

1. Be prepared to share a finding with the class:
    - What did the plan get right about the data model?
    - What did the comparison agent need you to supply or verify?
    - How would you use Plans differently on a future project?

> **Tip:**
> AI-assisted planning is a starting point, not a finished blueprint. The differences between a generated plan and a working solution show where human judgment, domain knowledge, and testing add value.

## Verify your work

Before you finish, confirm the following:

- The **Contoso Service Assistant** uses the Microsoft Copilot harness and has the Work Order table configured as knowledge.
- Four suggested prompts are saved in **Greeting & prompts**.
- The **work-order-escalation** skill provides a checklist and asks for a Work Order reference when one is missing.
- Preview checks show record-grounded answers where data is available, appropriate handling of missing information, and no claims of completed updates or notifications.
- **Bonus task only:** The **Plan Comparison Assistant** uses your inspection notes and the configured Dataverse sources without claiming to have inspected the full solutions.
- **Bonus task only:** You can explain one similarity, one difference, and one addition beyond the plan using evidence you checked in Power Apps.
