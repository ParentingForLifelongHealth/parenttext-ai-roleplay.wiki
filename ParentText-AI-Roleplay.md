Welcome to the ParentText AI Roleplay wiki!

[Parenting for Lifelong Health](https://www.parentingforlifelonghealth.org/) (PLH) has developed ParentText, a chatbot that delivers evidence-based parenting programs through messaging platforms like WhatsApp. 

To enhance ParentText, PLH in collaboration with [Humblebee](https://www.humblebee.se/) have developed the Parent Prep Lab, a generative AI feature that allows parents to role-play parenting skills with a personalised "child-bot" and receive feedback about skill application.

The objective for the project is to answer the question: Can AI do effective role play taking on the role of both the child and the facilitator in a chat format. 

# Overview 

The goal is to create a chat based experience for a user (Parent) to roleplay parenting scenarios with an AI-child and an AI-facilitator or coach. 


# Design & Approach

How do we make AI behave in a certain way and conform to our expectation? What do we optimize for if there is no "ground truth" and no obvious quantitative measure of quality? We opted to design for including expert feedback throughout the development. Moreover, we decided to (as far as possible) decouple the more static elements in source code from an extended `scenario configuration file` where scenarios,   LLM prompts and various other configurations are set. This allows designers or subject matter experts to quickly test and iterate on scenario design and AI roleplay behavior without needing to alter any code.

Moreover, to 


![Iteration loops](https://github.com/user-attachments/assets/6ccc3738-a9a9-491e-bb27-1f96982c0d1c)




In the project [repository](https://github.com/ParentingForLifelongHealth/parenttext-ai-roleplay) 




