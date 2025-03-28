**Welcome to the ParentText AI Roleplay wiki!**

[Parenting for Lifelong Health](https://www.parentingforlifelonghealth.org/) (PLH) has developed ParentText, a chatbot that delivers evidence-based parenting programs through messaging platforms like WhatsApp. 

To enhance ParentText, PLH in collaboration with [Humblebee](https://www.humblebee.se/) have developed the Parent Prep Lab, a generative AI feature that allows parents to role-play parenting skills with a personalised "child-bot" and receive feedback about skill application.

The objective for the project is to answer the question: Can AI do effective role play taking on the role of both the child and the facilitator in a chat format? 

# Overview 

The goal is to create a chat based experience for a user (Parent) to roleplay parenting scenarios with an AI-child and an AI-facilitator or coach. 

A "scenario" is the situation that will be enacted via roleplaying, and will have certain objectives, duration, context, and AI behaviors set by the designer of the scenario.  How we define a roleplay conversation and the constraints we impose on the conversational structure is covered in [[Conversational Structure]]. How to construct and refine scenarios will be covered in [[Scenario Design]].

A specific instance of a roleplay parenting scenario ("Give Praise") is provided in [[Roleplay Example]] and also explains the connection to the scenario design. 


# Design & Approach

How do we make AI behave in a certain way and conform to our expectation? What do we optimize for if there is no "ground truth" and no obvious quantitative measure of quality? We opted to design for including expert feedback throughout the development. Moreover, we decided to (as far as possible) decouple the more static elements in source code from an extended `scenario configuration file` where scenarios,   LLM prompts and various other configurations are set. This allows designers and subject matter experts to quickly test and iterate on scenario design and AI roleplay behavior without needing to alter any code.

Moreover, to further increase the speed of prototyping we use two separate environments: "The Lab Environment" and "Production Environment". The purpose of the former is to quickly create, test and iterate a `scenario configuration file`, which can then be consumed by the latter to serve up a multi-user solution via, e.g.,  Whatsapp or Telegram.  The code base for the two environments are provided in the project [repository](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay).


[[https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/blob/main/assets/IterationLoops.png|alt=Iterations]]

## Lab Environment

The purpose of the [Lab environment](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/tree/main/PLH-python) is to provide a fast way for a single user to iterate on a `scenario configuration file`, experiment with model selection, prompts and scenario settings. The python code uses an open source Large Language Model (currently using models served by Together AI) and will create a chat experience in the terminal. 

Roleplay "traces" (logs with conversation history and metadata) are automatically created. Once an working draft of  

## Production Environment

The purpose of the [Production environment](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay/tree/main/PLH-node) is to take the scenario configurations obtained through iteration in the Lab environment and serve them up in a Whatsapp / Telegram / Slack / etc context via the use of TextIt.

# Future Work and Extensions

The current work was intended as a proof-of-concept to assess the viability of current large language models to facilitate _good enough_ roleplay sessions in a mobile setting. However, the steps toward a full production deployment are not extensive:
* The separation between code and scenario configurations allow for ease of creating multiple scenarios.
* Multiple language support mainly relies on the capabilities of the underlying LLM, and only small changes in the initialization of scenarios are needed to support dozens of languages. The POC has been tested in English and Spanish.
* The Production environment as-is can handle a very large number of users if deployed on elastic cloud servers. The LLMs used are serverless and scalable. What needs to be added or further developed would be:
    * Monitoring
    * Error handling
    * Multiple environments (Prod, Staging etc)
    * (Maybe) support for hosting the backend in multiple regions
* As open source LLMs constantly improve, one would want to swap the currently used model for a new model and not have to do extensive manual testing. We would recommend to first produce a set of annotated conversation traces where domain experts have rated and commented on the LLM responses and reasoning, and then run multiple roleplay instances where the role of the user (Parent) is taken by another LLM, and use [LLM-as-a-judge](https://huggingface.co/learn/cookbook/en/llm_judge) to assess the quality of the reasoning and responses (based on the expert annotations). The is shown as the 3rd iteration loop above.

* Voice. Going from text-based to voice-based roleplay could aid adoption and lower the barrier of entry. Our recommendation to do this is to leverage on-device functionality as much as possible, and keep the the overall design very similar (although voice interactions may lead to much longer user inputs, and may change the nature of a typical conversation):
    * Voice input: depending on device an application, there is either a dictation option where the device turns speech to text, which then flows into the current implementation as before. If the application instead creates an audio recording that gets sent, a speech-to-text step needs to be added, for which there are many options. 
    * Voice output: In this case our application needs to output 2 audio streams, one for the Child and one for the facilitator. By keeping the current implementation as is, one can add a text-to-speech step at the end of each interaction, using, e.g., the [Cartesia Sonic](https://www.together.ai/blog/build-ultra-low-latency-voice-ai-applications-with-together-ai-and-cartesia-sonic) models on Together AI, which includes voice options for "child", "professional woman", "teacher lady" and many others that could be used to give voice to the AI participants in the roleplay scenarios.







