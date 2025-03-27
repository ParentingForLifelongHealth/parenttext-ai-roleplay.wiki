This page outlines the overall logic and structure of the roleplay.

# Roleplay Participants

The AI-assisted roleplay is designed around the following participants:
* Parent (P): the user
* Child (C): A large language model (LLM)
* Facilitator (F): A large language model (LLM) that provides feedback and scaffolding to the Parent


# High level structure and context

The intended roleplay will occur in the broader context of [ParentText](https://globalparenting.org/parenttext/). For the purpose of this project we have designed it as a standalone application with integration to [TextIt](https://textit.com/), which is the platform used by ParentText.

Every conversation is initiated by a `scenario description` that sets the scene. This is then followed by a number "turns" (or rounds) of conversation. A new turn starts anytime the Parent inputs a response. The number of turns in a roleplay does not have to be set, but different conditions that end the conversation can be defined in the `scenario configuration file`. See [[Scenario Design]] for details.

![Mechanics](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/blob/main/assets/roleplay%20mechanics.png)


# Turns

How a specific turn unfolds (i.e., if only the Child responds, only the Facilitator, or both) is mainly determined by the Facilitator LLM and its interpretation of the set scenario objectives and current conversation history. See [[Roleplay Example]] for a detailed example of a conversation.

![Turn structure](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/blob/main/assets/turn%20structure.png)


