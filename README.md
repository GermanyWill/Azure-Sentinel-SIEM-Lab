# Azure-Sentinel-SIEM-Lab

## Objective

With this project I created my very own HoneyPot and forwarded the logs into Azure Sentinel. I used Azure to create my virtual machine.  I used the SIEM tool Sentinel to manage it.

### Skills Learned

- Advanced understanding of SIEM concepts and practical application.
- Proficiency in navigating Azure and its resources.
- Ability to generate and recognize attack signatures and patterns.
- Enhanced knowledge of how to read and analyze security logs.
- Development of critical thinking and problem-solving skills in cybersecurity.

### Tools Used

- Security Information and Event Management (SIEM) system for log ingestion and analysis.
- Log Analytics Workspace in Azure for log consolidation.
- Telemetry generation tools to create realistic network traffic and attack scenarios.

## Steps
•	First, I opened the Azure Portal and created a Virtual Machine.
•	I left the machine with mostly default settings. 

<img width="998" height="390" alt="image" src="https://github.com/user-attachments/assets/03fe6547-21b8-444f-a336-46b207a83b59" />

•	I created an inbound rule inside of the security group that allows all inbound traffic to the VM.
<img width="961" height="438" alt="image" src="https://github.com/user-attachments/assets/ef03fb21-cc43-4791-9dec-a1f79e55b87a" />


•	Finally, I created the machine.
•	I then wanted to create my own custom log that could discover what geographical area the attackers were coming from. 
•	To do that I went to Log Analytics Workspaces and created one with default settings. 

<img width="1125" height="517" alt="image" src="https://github.com/user-attachments/assets/5d24ccc8-50a6-4f46-b4b5-d118d967cc0f" />


•	After I went to Microsoft Defender for Cloud and enabled the ability to gather logs from the VM into the LAW (Log Analytics Workspaces).

<img width="1016" height="485" alt="image" src="https://github.com/user-attachments/assets/a842e19c-38bb-45f5-821c-c7c0b6e9a9e8" />


•	I went to environment settings then to defender plans and turned on the servers. I then went to data collection and selected all events. 

 <img width="1033" height="454" alt="image" src="https://github.com/user-attachments/assets/e5889619-5a5e-454d-8b2f-1bd653aad6da" />

 
•	I then went back to the LAW and connected it to my virtual machine.

<img width="1016" height="508" alt="image" src="https://github.com/user-attachments/assets/9f697eca-9cfe-4d8a-9de6-f457d737c582" />

 
•	I then setup the SIEM Sentinel and added it to the workspace that we created.
•	Next it was time to log onto the VM. I went to the virtual machine inside of azure and copied the public IP address. I opened up Remote Desktop Protocol, pasted the IP address and then entered my credentials. 
•	If you fail the login purposely and then open event viewer and go to security logs you will see the code 4625, and these are going to be the types of logs that we are monitoring.

<img width="1034" height="413" alt="image" src="https://github.com/user-attachments/assets/d5f6f1d0-89ef-4416-b724-8d7cb927fe6f" />


•	I went back to my real computer and attempted to ping my VM however the request was timing out.
•	I could have just enabled ICMP, but I decided to disable the entire firewall completely.
•	After disabling the firewall my ping request successfully went through.

<img width="1016" height="532" alt="image" src="https://github.com/user-attachments/assets/6cd50848-97f1-4bb5-86bc-399c3719edf6" />


•	At this point the Honeypot has successfully been created. 
•	Going back to the VM, I then copied a script from Josh Makador on Github. I opened up PowershellISE, clicked new and pasted the script into the shell and saved it to the VM desktop.
 
<img width="908" height="489" alt="image" src="https://github.com/user-attachments/assets/f0d05337-a2e7-4e64-b4c2-f8a94295eb1e" />
<img width="998" height="557" alt="image" src="https://github.com/user-attachments/assets/74d6da46-eb94-48bc-ab09-3ec07a8c004e" />


•	I then created a free account with ipgeolocation.io to receive an API key that will give me access to the longitude and latitude of the failed logon attempts.
•	This script is a loop that looks through the event viewer logs for failed log on attempts (4625) and it inputs the information such as the IP addresses to get geolocation data. 
•	I ran the script to see if it worked and it indeed showed my failed logon attempt. 
•	If you purposefully fail the logon the script will automatically update the logs. It will be put into a Text Document called “failed_rdp”. The path to that document is (C:\programdata\failed_rdp.log).

<img width="1016" height="528" alt="image" src="https://github.com/user-attachments/assets/910744d5-5cbc-43c8-92fe-b94c27a57fd5" />



•	Next, I created a custom log inside of Azure LAW.
•	I created an MMA based log.
•	Since the file that I had to insert was on the VM I just copied the contents inside of the “failed_rdp” text document and pasted them inside of notepad on my real computer. I then saved those notes into a file and inserted them into the sample file section. 
•	I clicked next and was prompted to enter the collection path which was (C:\programdata\failed_rdp.log).
•	I created the new logging tool and then waited approximately 20 minutes. I then tested it to see if the information was inputted.
•	Finally, I was met with this screen.

<img width="1026" height="536" alt="image" src="https://github.com/user-attachments/assets/5ff41249-8c2c-47e3-903c-fcf9bb95494f" />


The data is still raw and is not formatted very well but that is of course something that can be changed overtime. It can be made to be a map or table of data that shows all relevant information. The outcome of this project was successful. I was able to successfully create a honeypot using Azure and forward the failed logon attempts from the VM to Azure Logs. I learned more about how to navigate Azure and its services. I learned how to read and analyze security logs. Most importantly, I learned how to create a honeypot which I believe can always be beneficial to many different organizations. This project was an amazing learning experience, and I can’t wait to learn more.
