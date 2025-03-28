## Overview
Scenario design follows a structured approach to developing interactive role-playing experiences that help parents practice key parenting techniques in a simulated environment. These scenarios guide parents through realistic situations, allowing them to receive feedback and refine their interactions both during and after the role-playing.


## Key Components of a Scenario

Each scenario follows a structured format that ensures consistency and effectiveness. All the below aspects are included in a `scenario configuration file` using a [YAML](https://en.wikipedia.org/wiki/YAML) format. The main components include:

1. **Scenario Name** – A brief, descriptive title summarizing the focus of the interaction.

2. **Scenario Description** – A short narrative setting the context for the scenario, including relevant background details.

3. **Conversation Initiator** – Defines whether the parent or AI-child starts the interaction.

4. **Objectives and Do’s and Don’ts** – Clear guidelines on what the parent should achieve in the scenario, grounded in best practices for parent-child interactions. A structured list of encouraged behaviors and actions to avoid, ensuring the parent develops effective communication skills.

5. **Conditions for AI Responses** – Decision-making rules for the AI to determine the next step and what turn type to choose next. These also include a short description of what happens after each path.

6. **System Prompts** – Specific instructions guiding AI behavior, ensuring realistic, engaging, and contextually appropriate responses.


## How to Create a Scenario

To develop a new scenario, follow these steps:

1. **Define the Focus**

* Choose a specific parenting skill or challenge to address (e.g., giving praise, setting routines, managing emotions).

2. **Set the Scene**

* Write a concise but descriptive scenario introduction. This should provide the necessary context while leaving room for natural interactions.

3. **Establish Learning Objectives and Create Do’s and Don’ts**

* Outline the key takeaways for the parent. Each objective should align with evidence-based parenting techniques and practical application.
* List behaviors the parent should aim for and those they should avoid. Provide clear examples to help the AI-facilitator guide their responses.

4. **Design AI Response Paths**

* Define conditions for different response types (e.g., neutral child response, positive reinforcement, facilitator intervention). This ensures the AI reacts appropriately to a wide range of parental inputs.

5. **Write System Prompts**

* Develop structured prompts for both the AI child and facilitator to ensure consistent and realistic interactions. These should align with the scenario’s objectives and maintain engagement.

6. **Define Exit Conditions**

* Specify when the scenario should end, such as when the parent successfully demonstrates a target behavior multiple times.

7. **Models**

* Specify the Large language model endpoint to use for the Child and Facilitator. Currently [Together AI's](https://www.together.ai/models) model library is used, but can be easily replaced with something else.


## Example: “Give Praise” Scenario

* **Scenario Name**: Give Praise

* **Description**: You were busy paying at the store. Your child wanted your attention to say something, but managed to wait without interrupting until you were done.

* **Objectivesa, Do's and Don'ts**: Encourage parents to use specific, warm, and effort-focused praise. Use labeled praise, recognize effort, and make praise feel genuine. Avoid sarcasm, over-exaggeration, or comparisons with others.

* **Response Paths**: AI responses are determined based on the parent’s alignment with the objectives, ensuring meaningful interactions.

* **Exit Conditions**: The scenario ends when the parent successfully praises their child twice within at least four turns.

By following this structured approach, new scenarios can be developed to address a variety of parenting challenges, ensuring parents receive valuable practice in strengthening their communication and relationship with their child. The above example is a highly simplified version - see [Give Praise scenario configuration file](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/blob/main/PLH-python/config/give_praise_english.yaml) to get a more complete example.