# Short description
Simulate brain areas with agents.

# Orchestration schema

> For every area Input and Output are saved in a short (context window size) and middle term memory (episodic and semantic)
> Long term memory is saved across all area (handling data race might be challenge), hence multimodal.

Text area <br>
----------------------------

<br>
Short term memory -> Middle term memory (episodic & semantic) -> Multimodal Long term (episodic & semantic) <br>
 ^ <br>
Text -> LLM -> Answer / Embedding -> answer ----> Reasoning area <br>

Reasoning area (architecture still in progress) <br>
---------------------------- 

<br>
Multimodal input (when an area can't resolve the task itself) + context from brain areas (+ memory) -> Two LLM (inside voice like most reasoning AI model) -> answer <br>
<br>

Visual area (architecture still in progress) <br>
----------------------------

<br>
Visual input -> Sam 3 for zone of interest + superpixel cutting for unknown objects -> VLLM (or CNN) for object classification ---> if relations between elements (or decision or planning) is necessary go to reasoning <br>

Speech area (architecture in progress) <br>
----------------------------

<br>
Audio input -> Separate different "tracks" among the audio <br>
-> speech to text -> text area <br>
-> classification of other sounds <br>
-> pattern recognition on audio (for music and known sounds) <br>
                                                          
# Tasks
- [x] Text agent
  + [x] RAG agent 
  + [x] Neo4j for memory
  + [ ] Link Neo4j and Text agent
  + [ ] Use langchain thread to save middle memory and long term memory
  + [ ] handle unknown information (hop question for the model to get information)
- [ ] Reasoning agent
  + [ ] Link memory and Reasoning agent for a modality (read)
  + [ ] Link memory and Reasoning agent for a modality (write)
  + [ ] Handle multiple modality during reasoning
- [ ] Visual agent  
  + [ ] Separation of zone of interest
  + [ ] Define interaction between zone of interest and classification model
  + [ ] Define what format is used to transfer informations to the reasoning area
- [ ] With two agents and reasoning start to experiment backpropagation on the circuits used by models to complete a given task 
- [ ] Speech agent
  + [ ] Model to separate sounds in an audio
  + [ ] Define models to handle different type of sounds
