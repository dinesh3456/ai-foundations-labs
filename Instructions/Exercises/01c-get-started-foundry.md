---
lab:
    title: 'Get started with Microsoft Foundry'
    description: 'Complete the official Microsoft Learn lab to create a Foundry project, then set it up for the course scenario.'
    module: 'Module 1: AI foundations, machine learning and responsible AI'
    level: 100
    duration: 40
---

# Get started with Microsoft Foundry

In this exercise, you complete the official Microsoft Learn lab **Get started with Microsoft Foundry**, which creates the Foundry project you use for the rest of the course. Then you make three small changes so that the project is ready for the client-operations scenario.

This exercise should take approximately **40** minutes to complete (30 minutes for the Microsoft lab and 10 minutes for the course steps).

> **Note**: You need an Azure subscription for this exercise. Your facilitator tells you which subscription and resource group to use.

## Complete the Microsoft Learn lab

1. In a web browser, open the exercise **[Get started with Microsoft Foundry](../Labs/00-explore-foundry.md)**. This is Microsoft's exercise with our course names already filled in. The original is at `https://microsoftlearning.github.io/mslearn-ai-fundamentals/Instructions/Exercises/00-explore-foundry.html`.

    > **Note**: This is the only Microsoft Foundry lab in Module 1. The same site has other exercises; you use them in later modules, not now.

2. Follow the exercise instructions, with these course settings:
    - **Project name**: `clientops-<team>`, for example `clientops-team3`
    - **Foundry resource**: `clientops-<team>-resource`
    - **Subscription** and **Resource group**: *the ones your facilitator gives you*
    - **Region**: *any region the lab or portal marks as recommended*

    > **Tip**: Make a note of the region you selected. You'll need it later.

3. When the lab tells you to clean up, **don't**. Keep your project, because every capstone uses it.

## Prepare the project for the course

1. In the Foundry portal at `https://ai.azure.com`, open your `clientops-<team>` project.
2. In the navigation pane, select **Catalog**, then the **Models** tab. Search for `gpt-5.4-mini`, select it, and then select **Deploy** with the default settings.

    If the Microsoft lab already had you deploy this model, skip this step. If you see a quota error, select **Browse more models** and deploy any available GPT-5 family model.

3. In the model playground, in the **Instructions** box, enter:

    ```text
    You are an assistant for a returns and claims team at an online retailer. Classify each customer email as one of: return_request, refund_status, damage_claim, wrong_item, warranty, delivery_issue, other. Give the label and one sentence explaining why.
    ```

4. In the chat box, enter the following email and view the response:

    ```text
    The kettle from order ord 5120 arrived with a cracked base and the box was crushed. Photos attached.
    ```

    Hopefully the model replied `damage_claim`, with a reason about the cracked base. You have just used a general model as a classifier with no training data, which is called *zero-shot classification*. A traditional machine learning model would need hundreds of labelled emails to learn the same job.

5. Record your project name, region, project endpoint and model deployment name. You need them in **Capstone 1**.

## Summary

In this exercise, you created your course project using the official Microsoft lab, deployed the model used throughout the course, and tried it as a zero-shot classifier on a real-looking customer email.
