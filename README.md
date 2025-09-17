# N8n: Custom Chatbot


Add an AI agent node and connect it to the chat trigger node. 


<img width="1125" height="320" alt="image" src="https://github.com/user-attachments/assets/0144cab7-002c-4f90-9cb8-3a1297c914b9" />


Set up the AI service by choosing a model, such as Google Gemini, and inserting the API key.


<img width="316" height="284" alt="image" src="https://github.com/user-attachments/assets/0c4c1ed9-eb0f-4cdb-b344-42cda7b5a8c9" />   <img width="751" height="347" alt="image" src="https://github.com/user-attachments/assets/8c4d6a3d-8317-4499-bcfc-31747f948e4e" />


<img width="850" height="315" alt="image" src="https://github.com/user-attachments/assets/0d55b24e-7d2b-40dc-ad1c-7e60a2603926" />


Test the chatbot by interacting with it in the chat window. 

<img width="891" height="389" alt="image" src="https://github.com/user-attachments/assets/81a90376-d05a-49e1-88fc-f85209441985" />

The chatbot can respond to basic queries but lacks memory for previous interactions.

Key takeaways “Two ways to give LLMs access to your data"

•	Knowledge Cutoff and Internal Data Access: LLMs have limitations, such as a fixed knowledge cutoff date and no access to internal data.
•	Fine-Tuning: This involves training a pre-trained LLM on your proprietary data to create a custom model. It offers deep integration but is complex and costly.
•	Context Augmentation (Prompting): Instead of altering the model, this method involves feeding the model the necessary context at runtime. It's simpler and more flexible but has limits on the amount of information that can be included.

We’ll build our custom chatbot with context augmentation for HR department.

For reference : 
https://github.com/LinkedInLearning/create-custom-chatbots-with-n8n-and-vector-search-4078220

Click ‘simple chatbot’ > simple_prompt.txt > copy the whole prompt.
Open the ‘AI agent’ node > click ‘add options’ > paste the whole prompt that copied earlier in github repo.

<img width="364" height="639" alt="image" src="https://github.com/user-attachments/assets/324cda4c-d270-4fb0-a04f-2801eb2db2b3" />

Then try it out. Clear the previous execution and try to chat again.

<img width="1136" height="198" alt="image" src="https://github.com/user-attachments/assets/5a2ab6a0-c7fc-4136-baf1-18aef31917a1" />

You see that it follows the prompt that I pasted in the system message.
Next Is I have to put the memory to the AI agent so it will remember the conversation. Right now the chatbot currently doesn't retain conversation history, meaning it can't reference previous interactions within the same chat session. :

<img width="1118" height="186" alt="image" src="https://github.com/user-attachments/assets/4b28c118-ed74-4708-a1ed-71cb1889dc41" />

I will be using a n8n built-in memory for AI agent :


<img width="395" height="308" alt="image" src="https://github.com/user-attachments/assets/d08d55c7-fa1b-43bf-8d0b-6f341b375446" />  <img width="417" height="381" alt="image" src="https://github.com/user-attachments/assets/8cb17c37-55b8-4efb-b3ae-cbdebae6d7b9" />

Now let’s try it out again :

<img width="500" height="205" alt="image" src="https://github.com/user-attachments/assets/e28d8fb6-a57e-4d3a-963e-7deb8b1a8b6d" />  <img width="376" height="203" alt="image" src="https://github.com/user-attachments/assets/dc51eb29-79e9-43dc-b31c-2f111e4da2de" />


Now, n8n has a memory function that allows the chatbot to remember previous messages in a conversation.

To put my work online, double click the chat trigger. Turn on the ‘make chat publicly available’
Copy the provided URL.
Also activate the workflow : 


<img width="215" height="440" alt="image" src="https://github.com/user-attachments/assets/8cde4ab0-debd-473d-ab45-28c4984c8767" />  <img width="704" height="168" alt="image" src="https://github.com/user-attachments/assets/6b6da90b-eb43-4c26-b927-528153355003" />


<img width="996" height="447" alt="image" src="https://github.com/user-attachments/assets/d44cea4a-201d-4fc3-885a-4135376f1683" />


<img width="1017" height="607" alt="image" src="https://github.com/user-attachments/assets/11e279b9-139d-46fc-b6c7-1d0e22cc5aea" />

============================================================================

Retrieval-augmented generation (RAG)
•	Smart Context Augmentation: Instead of feeding entire documents into a prompt, only the relevant pieces of information are included, making the process more efficient and scalable.
•	RAG Process: The RAG process involves storing documents in a searchable database, retrieving relevant chunks when a question is asked, and using these chunks to generate accurate responses with an LLM.
•	Embeddings and Semantic Search: Documents are broken into smaller chunks and converted into numerical vector embeddings, allowing for efficient and meaningful search results.


Go to : https://www.pinecone.io/   sign up or login
Save your API key : 

<img width="638" height="306" alt="image" src="https://github.com/user-attachments/assets/89a32d94-b5b8-40c0-985b-d1023973e8e2" />

Create new index and select ‘Manual Configuration’

<img width="757" height="350" alt="image" src="https://github.com/user-attachments/assets/04a3a61c-dd96-4ac8-9a32-32b9fdfee1f8" />

Leave the rest as is, scroll down and click ‘create index’
Go back to n8n overview and create new credential
Search for ‘pinecone’ and paste the API

<img width="470" height="236" alt="image" src="https://github.com/user-attachments/assets/091e92e8-6fe4-45f8-8f8f-2d260cae044c" />

<img width="1125" height="164" alt="image" src="https://github.com/user-attachments/assets/546cf0e6-7b24-45e9-a1be-9cd3180d4ac3" />

Create a new workflow and put a manual trigger for testing. we can change this later on.
Add another node ‘Edit Fields’
Note : will be using the same github repo that I used In hr chatbot.
https://github.com/LinkedInLearning/create-custom-chatbots-with-n8n-and-vector-search-4078220/tree/main/advanced-chatbot/documents

<img width="1159" height="356" alt="image" src="https://github.com/user-attachments/assets/06582f1d-51c1-4df1-9201-ad13c95634cc" />

Click ‘Execute step’

<img width="1044" height="716" alt="image" src="https://github.com/user-attachments/assets/02663558-b0ab-44ef-87e6-2b9a80d3c30e" />

Add another node ‘github’ > ‘List files’ > connect your github account in credential.
Drag each json key to the list file
Click ‘Execute step’

<img width="1125" height="473" alt="image" src="https://github.com/user-attachments/assets/46fc859a-2016-405e-b65b-19e267073b50" />

Add another node of ‘github’ > ‘get file’
Click the dropdown under the ‘input’ and select ‘Edit fields’
Drag again the ‘repo_owner’ and ‘repo_name’ to the field of ‘Get file’
For the file path, click the dropdown again and select the previous node.
Drag the ‘path’ key to the ‘File path’. Click ‘Execute steps’ again. : 

<img width="1125" height="657" alt="image" src="https://github.com/user-attachments/assets/d995cd26-7709-4488-95a3-bbba912d02b5" />

Add another node, search for ‘Pinecone Vector Store’ > ‘Add documents to vector store’
Put the pinecone account created earlier in credential.
Select the index created earlier in pinecone.

<img width="609" height="756" alt="image" src="https://github.com/user-attachments/assets/3ad9f2dc-3452-4247-972f-06f89483c677" />

Click the ‘+’ sign in embeddings and search for ‘gemini’ 

<img width="689" height="394" alt="image" src="https://github.com/user-attachments/assets/5a8a5c85-4e95-4f2c-8bf4-899c544038d0" />

Connect your account in credential.   

<img width="448" height="408" alt="image" src="https://github.com/user-attachments/assets/2fc7d9fd-1246-4a56-92d2-2326d3263b81" />

Click again the other ‘+’ sign and select ‘Default data loader’
Change the input to ‘Github – Get a file’ and drag the ‘URL’ key to ‘Document URL’

<img width="1125" height="869" alt="image" src="https://github.com/user-attachments/assets/502e28bd-8ce2-4553-b536-27017ac73f71" />

Click the ‘+’ sign in ‘text splitter’ and select ‘Recursive Character Text Splitter’

<img width="897" height="491" alt="image" src="https://github.com/user-attachments/assets/c1c3b124-d025-4f37-9113-3081ef55bda4" />

<img width="342" height="306" alt="image" src="https://github.com/user-attachments/assets/898af043-1893-460c-8abe-e8692acab1c1" />

Now try to execute the whole workflow. Once done, go check the pinecone : 

<img width="948" height="552" alt="image" src="https://github.com/user-attachments/assets/0cee97e4-741f-496c-ad2b-18258d710b53" />

It records different chunks of data.
One more problem is, when we execute the workflow multiple times, it will not actually update our existing vectors instead add new vectors as they’re coming in even if they’re the same documents.
One easy fix is just recreate the vector space eveytime from scratch.
Add another node between ‘get a file’ and ‘Pinecone vector store’

<img width="994" height="238" alt="image" src="https://github.com/user-attachments/assets/0f81777f-9efc-4de1-baf7-01b326b254a2" />

Click the ‘+’ sign. Search and add an ‘HTTP Request’
Paste the pinecone host URL to the HTTP Request URL. Add ‘/vectors/delete’ at the end.
Follow the image below for other details :


<img width="758" height="614" alt="image" src="https://github.com/user-attachments/assets/c067c174-92af-4c43-befe-19d25560d936" />

‘Execute step’ then go back to pinecone to check if it will delete the data :
Note : see that I encountered an error because the data is just deleted to pinecone database.
Set the ‘http request’ to continue on error at ‘Settings’


<img width="604" height="215" alt="image" src="https://github.com/user-attachments/assets/4aaaa0f1-444f-494d-b022-68efe0162c0c" />  <img width="336" height="421" alt="image" src="https://github.com/user-attachments/assets/6f86d914-4556-4f03-b86d-e040b73db532" />

Add another connection from ‘github – get a file’ and ‘Pinecone Vector Store’. Click the ‘+’ icon to add a node and select ‘Merge’.

<img width="1000" height="224" alt="image" src="https://github.com/user-attachments/assets/b0d00d89-e380-47c1-8e5b-15f7e89005db" />

<img width="555" height="683" alt="image" src="https://github.com/user-attachments/assets/17d7ef42-8cdc-4349-b2f5-2efc2119540b" />

Re-wire the connection : 

<img width="1125" height="242" alt="image" src="https://github.com/user-attachments/assets/27075a62-978e-476c-86f4-6b6dfe1481f7" />


Now im done creating a workflow that store data in pinecone, next to do is to create workflow to retrieve the data in pinecone.

Create new workflow. Add the trigger ‘When executed by another workflow’.
Add field named ‘query’ and type ‘String’ then execute step.
 Edit the output changing the ‘null’ to ‘sick days’ then ‘save’.


<img width="1125" height="274" alt="image" src="https://github.com/user-attachments/assets/d00af2ae-d6fe-451f-b346-1caea577163a" />

Add another node of ‘Pinecone Vector Store – get renked documents from vector store’
Drag the ‘query’ key in ‘prompt’.

<img width="731" height="402" alt="image" src="https://github.com/user-attachments/assets/1c1ca663-4e7e-4d45-ae94-44b24fbd71c3" />

Click the ‘embedding’ under the pinecone node then select ‘Embeddings Google Gemini’

Now try to ‘execute step’ in ‘Pinecone Vector Store’

<img width="1147" height="572" alt="image" src="https://github.com/user-attachments/assets/1572e090-20e4-466e-906d-e2eb90b4c54e" />


Add another node next to ‘Pinecone Vector Store’ and search for ‘Edit Fields’.
Add ‘Fields to set’. Drag ‘pageContent’ to ‘Content’ field
Drag ‘Document ID’ to ‘Filename’
Drag ‘Document URL’ to ‘URL’
Drag ‘loc.pageNumber’ to ‘Page’
Click ‘Execute step’ to test.

<img width="1125" height="599" alt="image" src="https://github.com/user-attachments/assets/ea73bd61-e8fc-4d23-a707-68f405517ae2" />


Add another node next to ‘Edit fields’ and search for ‘Aggregate’. Change the ‘Aggregate to ‘All Item Data’ then ‘Execute step’. 
Now I have 1 item instead of 5 item 

<img width="1125" height="593" alt="image" src="https://github.com/user-attachments/assets/d27b59a9-4378-48b2-a8b8-86bf4eb4d1ff" />

Add another node and search ‘Edit fields’. Add fields named ‘Response’ and put ‘{{ $json.toJsonString() }}’ in value. Execute again.


<img width="1125" height="576" alt="image" src="https://github.com/user-attachments/assets/383aefba-3c9e-4f4c-b916-07b597904e7b" />

This will aggregate the output into single text string to be sent to the chatboy for generating response.

Create a new workflow with the chat trigger. Add another node for AI Agent.
Add a ‘System Message’. Go back to github repo reference : advanced-chatbot/system_prompt.txt
Copy the whole text inside and paste it to ‘System Message’.
Add ‘Google Gemini Chat Model’ as Chat Model.
Add ‘Sampling Temperature’ in ‘Options’ and set it to ‘0’ .
add a ‘Simple Memory’ to the AI Agent.


<img width="285" height="361" alt="image" src="https://github.com/user-attachments/assets/4feb5036-a21d-445a-a9e2-b493a934073b" />  <img width="391" height="381" alt="image" src="https://github.com/user-attachments/assets/05a2c14d-fb28-4130-9b97-31f4bde8f4cd" />

Add a ‘Tool’ node for the AI agent and select ‘ Call n8n Workflow Tool’. Set the data retrieval workflow that done earlier.

<img width="325" height="600" alt="image" src="https://github.com/user-attachments/assets/29790f31-0f6f-483d-b01e-ee992e23befd" />  <img width="697" height="530" alt="image" src="https://github.com/user-attachments/assets/fd2d9d89-845b-4b24-af66-c5d64c6159c8" />


Try it out : 

<img width="997" height="469" alt="image" src="https://github.com/user-attachments/assets/682eabf3-d3a3-446d-9d39-0e4989bcfe45" />


Lastly. Publish the Chat online. Double click the Chat trigger and enable the ‘Make Chat Publicly Available’, copy the URL and paste it to web browser. Make sure the workflow is active.



Data Retrieval : 
<img width="1125" height="577" alt="image" src="https://github.com/user-attachments/assets/04ed8a7f-8a68-4680-a5a7-5b22b75867b3" />


Data Ingestion : 
<img width="1125" height="555" alt="image" src="https://github.com/user-attachments/assets/8c529ebe-c6cb-4076-bae6-15471f57416e" />


Advance Chatbot :
<img width="1125" height="649" alt="image" src="https://github.com/user-attachments/assets/b0b66b16-b458-42e5-939b-ec609c241027" />

