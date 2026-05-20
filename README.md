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

<img width="998" height="390" alt="image" src="https://github.com/user-attachments/assets/97c6f416-41cb-4c78-a3b0-412fe1110bae" />

•	I created an inbound rule inside of the security group that allows all inbound traffic to the VM.

<img width="961" height="438" alt="image" src="https://github.com/user-attachments/assets/799afefb-9993-431b-b6e2-337862f32bed" />

•	Finally, I created the machine.
•	I then wanted to create my own custom log that could discover what geographical area the attackers were coming from. 
•	To do that I went to Log Analytics Workspaces and created one with default settings. 

<img width="1125" height="517" alt="image" src="https://github.com/user-attachments/assets/ec270ec5-6f17-4d1d-a0b0-fc7700ccc8a5" />

•	After I went to Microsoft Defender for Cloud and enabled the ability to gather logs from the VM into the LAW (Log Analytics Workspaces).

<img width="1016" height="485" alt="image" src="https://github.com/user-attachments/assets/7e088fa4-0326-4402-acd9-2e02fc820467" />

•	I went to environment settings then to defender plans and turned on the servers. I then went to data collection and selected all events. 

 <img width="1033" height="454" alt="image" src="https://github.com/user-attachments/assets/a3398010-ea34-4e12-b339-63ac64459a40" />
 
•	I then went back to the LAW and connected it to my virtual machine.

 <img width="1016" height="508" alt="image" src="https://github.com/user-attachments/assets/e9a97746-5248-48d9-91e3-06392d505b91" />
 
•	I then setup the SIEM Sentinel and added it to the workspace that we created.
•	Next it was time to log onto the VM. I went to the virtual machine inside of azure and copied the public IP address. I opened up Remote Desktop Protocol, pasted the IP address and then entered my credentials. 
•	If you fail the login purposely and then open event viewer and go to security logs you will see the code 4625, and these are going to be the types of logs that we are monitoring.

 <img width="1034" height="413" alt="image" src="https://github.com/user-attachments/assets/06d1cd12-9538-4fb1-a422-7c151eabb508" />

•	I went back to my real computer and attempted to ping my VM however the request was timing out.
•	I could have just enabled ICMP, but I decided to disable the entire firewall completely.
•	After disabling the firewall my ping request successfully went through.

<img width="1016" height="532" alt="image" src="https://github.com/user-attachments/assets/0454f709-4b66-426a-aa7d-775d0027bbff" />

•	At this point the Honeypot has successfully been created. 
•	Going back to the VM, I then copied a script from Josh Makador on Github. I opened up PowershellISE, clicked new and pasted the script into the shell and saved it to the VM desktop.
 
 <img width="908" height="489" alt="image" src="https://github.com/user-attachments/assets/e2b09e66-2336-43d3-b746-7b1104a45cff" />
<img width="998" height="557" alt="image" src="https://github.com/user-attachments/assets/830070a8-6ad3-4b7a-9908-7ab8618aa947" />

•	I then created a free account with ipgeolocation.io to receive an API key that will give me access to the longitude and latitude of the failed logon attempts.
•	This script is a loop that looks through the event viewer logs for failed log on attempts (4625) and it inputs the information such as the IP addresses to get geolocation data. 
•	I ran the script to see if it worked and it indeed showed my failed logon attempt. 
•	If you purposefully fail the logon the script will automatically update the logs. It will be put into a Text Document called “failed_rdp”. The path to that document is (C:\programdata\failed_rdp.log).

 <img width="1016" height="528" alt="image" src="https://github.com/user-attachments/assets/d4a22d7f-b5ba-462d-839b-f8433a5b2211" />

•	Next, I created a custom log inside of Azure LAW.
•	I created an MMA based log.
•	Since the file that I had to insert was on the VM I just copied the contents inside of the “failed_rdp” text document and pasted them inside of notepad on my real computer. I then saved those notes into a file and inserted them into the sample file section. 
•	I clicked next and was prompted to enter the collection path which was (C:\programdata\failed_rdp.log).
•	I created the new logging tool and then waited approximately 20 minutes. I then tested it to see if the information was inputted.
•	Finally, I was met with this screen.

 <img width="1026" height="536" alt="image" src="https://github.com/user-attachments/assets/efb8c9a6-3816-486a-bad7-04dddc0c0125" />

The data is still raw and is not formatted very well but that is of course something that can be changed overtime. It can be made to be a map or table of data that shows all relevant information. The outcome of this project was successful. I was able to successfully create a honeypot using Azure and forward the failed logon attempts from the VM to Azure Logs. I learned more about how to navigate Azure and its services. I learned how to read and analyze security logs. Most importantly, I learned how to create a honeypot which I believe can always be beneficial to many different organizations. This project was an amazing learning experience, and I can’t wait to learn more.
