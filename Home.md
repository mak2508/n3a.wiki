Welcome to the n3a wiki! Generate data-driven insights into client-agent interactions, by identifying client sentiment and corresponding cause (discussion topics, word use, etc).

Storyline Agent uploads audio recording, and adds some relevant metadata.

Model 1: Transcription 
Inputs: audio file 
Output: transcription

Model 2: Summarization 
Dependency: model 1 
Inputs: transcript 
Output: summary. Ideally we can filter this for timestep (remove future events given a timestep) 
Extension: maybe we add a graphical view of the conversation events or something

Model 3: tone detection 
Inputs: audio file 
Output: sentiment, timestep pairs

Model 4: sentiment cause identification 
Dependency: model 2, 3 
Inputs: sentiment timestep pairs, summary (upto each timestep) 
Output: cause of sentiment

(If time permits) Model 5: Recommender 
Dependency: model 4 
Inputs: sentiment causes 
Output: for each agent/ across all agents recommendations on strategies to avoid negative sentiment and enhance positive sentiment For specific clients, recommended strategies for agents to employ

Interface The final interface should have some sort of screen to view all client interactions. Should this be an agent view or a manager view?