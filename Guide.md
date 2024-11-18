# Decky Script Runner Plugin Guide  

The **Decky Script Runner** is an essential tool for Steam Deck users who want to harness the power of scripting for automation, development, and multi-tasking. This guide will walk you through the main features of the plugin, explaining how to make the most of its capabilities.  

---

### Script Launcher  

The script launcher allows you to execute multiple scripts simultaneously. Imagine running several web servers or automating multiple tasks at once—the possibilities are endless. By default, the plugin opens a console when a script is run, giving you instant feedback and control. However, the script continues running in the background even after the console is closed. If you'd prefer a quieter experience, you can disable the automatic console opening through the plugin settings.  

---

### SideLoader  
![image](https://github.com/user-attachments/assets/1215af7f-0f63-4ebd-83bd-d81fabba4992)

The **SideLoader** is an integrated tool that makes script management simple and accessible. It features a built-in editor powered by Monaco, where you can create, edit, and test your scripts with ease. You can launch the SideLoader by clicking the <img height="15px" width="15px" src="https://github-production-user-asset-6210df.s3.amazonaws.com/26353631/387409006-a8da32d6-e172-46c2-b375-27ee1385de8a.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20241118%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20241118T221749Z&X-Amz-Expires=300&X-Amz-Signature=da7e9200956ede11677a7631a322d3168eb97cdb9c6dfe8ced09ccfa471bf959&X-Amz-SignedHeaders=host" /> button in the plugin menu. Once opened, the SideLoader displays the IP address where it’s running, so you can access it from a browser on any device connected to the same network, that address is also provided on a QR code next to the alert. This functionality ensures you have a seamless environment for script development without leaving your Steam Deck.

---

### Editing Scripts  
![image](https://github.com/user-attachments/assets/efb5c859-3432-4201-a1ab-58fc8643f9ce)

Scripts can be fully managed using the SideLoader, but if you prefer working directly with files, the plugin provides a symlink to the `/home/deck/decky-scripts` folder. You can create or upload scripts to this directory manually. To ensure your scripts are displayed properly in the plugin’s interface, you should include a metadata template at the top of your scripts. This template organizes information such as the script title, description, version, and root requirements, giving users a clear understanding of what the script does.  

Here’s the recommended metadata format:  

```  
----------metadata---------  
title: Install Nodejs  
description: Installs Nodejs on your steam deck  
image:  
author: Gr3  
version: 1.0.0  
root: true  
----------metadata---------  
```  

---

### Root Scripts  
![image](https://github.com/user-attachments/assets/b344856d-87e5-4c2b-b18b-32564bd93ea0)

Some scripts require root access to perform advanced tasks, such as managing system files or configuring system-level settings. These are referred to as root scripts. Scripts labeled as root in their metadata are carefully tested within the community to ensure they don’t cause harm to your Steam Deck. However, it’s important to exercise caution when running scripts from unknown sources, as they could potentially damage your system. If you’re developing a root script, simply set the `root` property to `true` in the metadata to allow the plugin to execute it with the necessary permissions.  

---

### Supported Languages  

The Decky Script Runner supports several popular scripting languages, giving you flexibility in how you automate and develop on your Steam Deck.  

- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" />  **JavaScript (Node.js)**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" /> **Python**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/lua/lua-original.svg" /> **Lua**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/perl/perl-original.svg" /> **Perl**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/php/php-original.svg" /> **PHP**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" /> **Bash**  
- <img height="15px" width="15px" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ruby/ruby-original.svg" /> **Ruby**  

If your preferred language isn’t listed, you can submit a feature request by opening an issue, and it may be included in a future update.  

---

### Community Scripts  
![image](https://github.com/user-attachments/assets/ed5dcd12-897c-4825-b12b-849d0d28f79e)

The plugin encourages collaboration by allowing users to share their scripts with the community. To contribute, simply follow the instructions provided in the [community repository](https://github.com/Gr3gorywolf/decky-script-runner-scripts). Once approved, your scripts will appear in the community scripts section of the plugin, making them instantly available to other users. This is a great way to share your ideas and contribute to the Decky Script Runner ecosystem.  

---

### Log Viewer  
![image](https://github.com/user-attachments/assets/3ff126c3-a4a8-455c-8583-7b6f21eff6bd)

Debugging and monitoring scripts is made easy with the built-in log viewer. This tool allows you to view real-time output from your scripts, helping you identify issues and track their performance. The log viewer is also available within the SideLoader, ensuring you have all the tools you need to develop and manage scripts efficiently.  

