In this group chat, there is a LLM-based "Mediator" tasked with keeping the conversation on topic, and Mr. Ratburn, an experimenter.

![image](https://github.com/user-attachments/assets/05349a30-0dd9-4525-9562-247abc7a4c52)

# LLM agents

## Setting up an agent
1. Go to ⚙️ Settings > Add a Gemini API key.
1. Create a new experiment. Add a "Chat" stage.
1. Add a "mediator," any LLM agent you'd like to participate in the conversation.

![image](https://github.com/user-attachments/assets/ccdc1ee3-b9ed-484f-8bd8-d0c9cd992ed9)

Here, we enable JSON parsing, which allows us to extract an additional `explanation` from the API. This is rendered below the mediator's responses in the first image.

Without JSON parsing, you could do a prompt like "Chime in if you think that the conversation is not about apples, to steer the conversation to apples. Otherwise, return with an empty string."

You can add as many agents as you'd like. Agents are called after every update to the conversation. If multiple agents would like to respond at the same time, one will be chosen randomly.

# Experimenter moderation

When previewing and monitoring an experiment, experimenters have access to a "Manual chat" panel on the right. This can be used to interact with the participants. 

![image](https://github.com/user-attachments/assets/7d3591a1-4a46-42b9-812c-7f9cd2fefb12)
