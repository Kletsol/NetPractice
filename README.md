*This project has been created as part of the 42 curriculum by lbonnet*

# NetPractice 🌐

<span style="color:turquoise">

## 📝 Description
</span>

The main goal of this project is to work with networks across 10 levels that must be solved.

For each level, a non-functional network diagram is displayed: the student must assign the  
appropriate IP addresses, subnet masks, default gateways, and routing table entries so that  
each network operates according to the established objectives.

<span style="color:turquoise">

## 🖥️ Instructions
</span>

<span style="color:orange">

### ➡️ Launch
</span>

**1-** Download the file attached to the project's page, and extract it into any folder of your choice

**2-** In this folder, execute 
```
👉 ./run.sh
```

**3-** This script will launch a web server and open the NetPractice interface in your web browser

**If the script does not work, you can access the project manually :**

**1-** Instead of step 2, execute
```
👉 python3 -m http.server 49242
```

**2-** Navigate to the URL "http://localhost:49242" in your browser

You may change the port number if it's already in use.

<span style="color:orange">

### ➡️ Usage
</span>

- Once the interface is open, enter your login to use your personal configuration

- Select training to play the 10 levels

- Fill the non-shaded boxes with the relevant data to meet the objectives

- Use the [Check again] button to verify whether your configuration is correct

- Don't forget to click [Get my config] to export your config file whenever you need to

- Once your configuration meets all the objectives, click [Next level] to continue  

*Note: you cannot continue until the exercise is successfully completed.*

    ⚠️ Again, before moving to the next level, don’t forget to export your  
    configuration using the [Get my config] button so you can add it to  
    your Git repository.

<span style="color:orange">

### ➡️ Submission
</span>

For submission, the 10 exported configuration files (one per level) must be placed at the repository  
root, alongside a README.md :

📁 netpractice   
├── 📄 level1.json  
├── 📄 level2.json  
├── 📄 level3.json  
├── 📄 level4.json  
├── 📄 level5.json  
├── 📄 level6.json  
├── 📄 level7.json  
├── 📄 level8.json  
├── 📄 level9.json  
├── 📄 level10.json  
└── 📄 README.md

<span style="color:turquoise">

## 📚 Resources
</span>

<span style="color:orange">

### ➡️ Links
</span>

Some articles and references I used during the elaboration of this project:

https://www.ionos.fr/digitalguide/serveur/know-how/cidr/

https://fr.wikipedia.org/wiki/Adresse_IP

https://fr.wikipedia.org/wiki/Mod%C3%A8le_OSI

https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/

<span style="color:orange">

### ➡️ Concepts studied
</span>

|Concept|Description|
|---|---|
|**TCP/IP adressing**|IPv4 structure with 4 octets, decimal notation|
|**Subnet masks**|Separate network and host, decimal or CIDR notation|
|**CIDR notation**|A shorter way to write masks (/18, /24, /30...)|
|**Default gateway**|Router interface used to exit a local network|
|**Router**|Device connecting multiple networks|
|**Routing table**|Interface for routers, detailing destination and next hop|
|**Switch**|Device connecting multiple others devices together to create a network|
|**OSI layers (3 here)**|Routing and IP assignation|
|**Private addresses**|Ranges : 10.x, 172.16-31.x and 192.168.x|
|**Reserved addresses**|First (network) and last (broadcast) address of a subnet|

<span style="color:orange">

### ➡️ Use of AI
</span>

I did not use AI for this project, as I was able to find all the necessary information online for the  
most part, and from my peers for the rest.
