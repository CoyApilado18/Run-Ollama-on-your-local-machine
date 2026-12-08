Installing Ollama natively inside WSL works perfectly, but you need to know how it interacts with your existing Windows install:  

`Port Conflicts`: Both versions run a background server on `port 11434`. If your Windows Ollama is active, your WSL version will fail to start. You must right-click the Ollama icon in your Windows taskbar tray and click Quit before starting it in WSL.  

`Separate Storage`: The WSL version will not share downloaded models with Windows. WSL will store models in your Linux home directory, which uses separate disk space.  

If you want to switch to the native WSL version, quit the Windows Ollama application from your system tray and you have 2 options to start Ollama:  

`Option A`: Start Ollama manually (Fastest)
You can launch the server manually with the below command. Keep that terminal tab open, open a new tab, and then run your verification command.  
1st WSL terminal (keep this open)
```bash
ollama serve
```
2nd WSL terminal, run the verification script:
```bash
curl http://localhost:11434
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