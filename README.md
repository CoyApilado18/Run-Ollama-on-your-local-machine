<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Run Ollama On Your Own Machine

**Project Link:** [View Project](https://nextwork.ai/projects/d29b3139-ab79-5c60-adc3-7ab2d8545479)

**Author:** Emmanuel Apilado

---

## Introducing Today's Project!

In this project, I'm going to install Ollama and run my first local LLM, chatting with an AI that runs entirely on my computer.

### Key tools and concepts

The key tools I used includes: \
\- qwen2.5, gemma3 AI models

Key concepts I learnt includes:\
\- Ollama as a local AI model you can use in your own machine.\
\- AI models that you can use for Ollama\
\- RAG\
\- System prompts (AI persona) and RAG to buld a better customized AI applications.

### Challenges and wins

This project took me approximately an hour that includes understanding the concepts of key tools used in this project.

## Installing Ollama for Local AI

In this step, I'm going to install Ollama, a tool that let's me run Large Language Models (LLM) directly on my machine. Running LLM locally means no API costs, complete privacy and the ability to work offline.

![Installing Ollama for Local AI](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/d29b3139-ab79-5c60-adc3-7ab2d8545479_h4n8k2m6)


OS for this project: Windows 11 - Windows Subsystem Linux (WSL)  

Installing Ollama natively inside WSL works perfectly, but you need to know how it interacts with your existing Windows install:  

`Port Conflicts`: Both versions run a background server on `port 11434`. If your Windows Ollama is active, your WSL version will fail to start. You must right-click the Ollama icon in your Windows taskbar tray and click Quit before starting it in WSL.  

`Separate Storage`: The WSL version will not share downloaded models with Windows. WSL will store models in your Linux home directory, which uses separate disk space.  

If you want to switch to the native WSL version, quit the Windows Ollama application from your system tray and you have 2 options to start Ollama:  

`Option A`: Start Ollama manually (Fastest)
You can launch the server manually with the below command. Keep that terminal tab open, open a new tab, and then run your verification command.  
```bash
ollama serve
```

`Option B`:  Enable systemd (Best long-term)  
This configures WSL to run background services automatically, just like a standard Linux system. If this file does not exist just create the file and proceed to step 2:  
1. Open the WSL configuration file:
```bash
sudo nano /etc/wsl.conf
```  

2. Paste these lines inside the file:  
```bash
[boot]
systemd=true
```  

3. Press `Ctrl + O` and then `Enter` to save. Press `Ctrl + X` to exit.  


4. Open a Windows PowerShell window and restart WSL:  
```powershell
wsl --shutdown
``` 

5. Open your WSL terminal and run the installer script so it detects systemd and registers the background service:
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

6. Verify the service starts automatically:  
```bash
curl http://localhost:11434
```  


- In case you see error `connection refused` check the status of Ollama. 
```bash
systemctl status ollama
```

- If it's inactive, start the ollama service
```bash
systemctl start ollama
```

- Then run the verification command again and you should see an output`Ollama is running`.
```bash
curl http://localhost:11434
```

### Verifying the installation

I ran a curl command \`curl http://localhost:11434\`.

Ollama runs as a local server on port 11434. When I send a request to \`http://localhost:11434\`, its checking if the server is up and ready to process AI requests. This is the same endpoint that applications use to interact with your local AI models.

## Pulling My First AI Model

In this step, I'm going to install an AI model named Qwen2.5-0.5B and start chatting with it.

![Pulling My First AI Model](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/d29b3139-ab79-5c60-adc3-7ab2d8545479_b5c9d3f7)

### Understanding model sizes

I pulled the model using Qwen2.5-0.5B,  it is a tiny, lightweight AI model from the Qwen series. With only 500 million parameters, it is designed to run efficiently on devices with limited computing power, like mobile phones or small edge devices, while still providing capable performance for basic language tasks.

## Chatting with My Local AI

I chatted with my local AI by asking if manual work is prone to human error. It responded with a well organized answer and provided bulleted points.  Though the response maybe different in cloud AI but with the same context and concept. With `Qwen2.5` (my local AI),  it's a simple response. This is because in Cloud AI like `ChatGPT` and Claude's `Anthropic`, they use larger models with hundreds and billions of parmaters running on powerful servers. But with the model that we are using (Qwen2.5-0.5B) it's just 0.5b parameters which is tiny equivalent to just 400mb.

![Chatting with My Local AI](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/d29b3139-ab79-5c60-adc3-7ab2d8545479_n1p5r9t3)

## Exploring Local AI Limitations

In this step, I'm going to discover what Local AI models can't do and understand RAG (Retrievel-Augmented Generation).

![Exploring Local AI Limitations](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/d29b3139-ab79-5c60-adc3-7ab2d8545479_d8r4t6w1)

### Understanding RAG

The AI couldn't answer because qwen2.5 are trained on general knowledge from the internet. `RAG` stands for Retrievel-Augmented Generation. RAG is a technique that gives an IA model access to relevant information to consult while it answers a question.

The best analogy that I can illustrate is that, think of you (the AI model) while taking an exam, uses an open-book or your notes (which is RAG) to referenece with to get answers for your exam questions.

## Creating a Custom AI Persona (see modelfiles/Modelfile)

In this project extension, I created a persona called `coding-tutor`. It behaves differently from the other models (Qwen & Gemma) as my custom AI `coding-tutor` responded exactly as I defined in my `system prompt` as its persona.

`gemma3` model responded with a straight-forward detailed answer while `coding-tutor`(my custom AI persona) responded with a friendly greeting, used simple language and analogies, broke down explanation step-by-step ang gives an encouragement response at the end. This was exactly the response I expected based on the custom persona I set in its system prompt.

![Creating a Custom AI Persona](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/d29b3139-ab79-5c60-adc3-7ab2d8545479_j3k7m2n8)

## Wrapping Up

I did this project today to learn how OLLAMA works and understand RAG. Another skill I want to learn is Build a RAG API with FastAPI.


`NOTES:` 

💡 Each new chat  
Each ollama run session starts fresh with no memory of previous conversations. This is important to know, local AI models don't retain context between sessions unless you build that capability yourself.  

💡 What's the difference between system prompts and RAG?  
`System prompts` define how an AI behaves. `RAG` helps define what an AI knows. Together, they let you build powerful, customized AI applications.  

💡 Modelfile (Custom AI Persona)  
A `Modelfile` is a simple text file that tells Ollama how to create a custom model. It specifies a base model and any customizations like system prompts.  

- Modelfile Syntax (Custom AI Persona)  
 `FROM` specifies the base model to build on.  
`SYSTEM` defines the system prompt that shapes all responses.   
The triple quotes `"""` allow multi-line prompts.  

💡We switched models (`Qwen2.5-0.5B` and `Gemma 3:1B`) for these reasons:  
You absolutely can create a system prompt for Qwen the first AI model we used. Almost every modern AI model supports custom system prompts to shape its persona.  

We only switch to different models to get other unique advantages:  
- Strengths: One model might be better at writing code, while another is better at translation.
- Licensing: Companies choose models based on their legal usage terms.
- Efficiency: Some models run much faster or use less memory on your hardware.  



