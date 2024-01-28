# Step 1: DOWNLOAD AND LOAD THE TEMPLATE
1. Download the template JSON-file from the github repository at https://github.com/balk77/node-red-buttonplus-menu
2. Open your node-red configuration page and create a new flow.
3. Import the flow (As mentioned, a fairly good understanding of Node-red is required. Google might be your friend here.)

Next to the new Flow, a new flow will be created with the name ‘Button+ modes’.

<img width="147" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/2d424d44-d4e0-41dc-bd0c-6c07bb15728c">

# STEP II: CONFIGURE YOUR MQTT BROKER/SERVER TO COMMUNICATE WITH NODE RED
The Flow has a preconfigured MQTT broker; the IP-address/domain name of your broker is most likely different from the one in the template, as (hopefully) are the user name and password. You have to change the credentials in the various mqtt nodes across the flow.
For now, we assume there is only one broker in the configuration. If you have more than one broker, you have to change each and every node-red node that receives or sends MQTT. In a common configuration using one broker, it is advisable to change the configuration of the broker in the template.

To do so:
* Look for an MQTT-node in the button+-flow, like the purple node below: 
<img width="185" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/ad17a90a-2293-43c3-94c6-f25073ab108b">

* Double click on that node
* A dialog will open with the default server’s IP-address. Click on the pencil to the right of the field:
<img width="121" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/0a8c5500-b309-44f7-964a-861d942e88ec">

* A new dialog box will open:
* In the connection tab, change the IP-address to the IP-address or domain name of your broker
<img width="461" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/b29e1841-e3c3-45c9-a37d-9991f8e6431c">

* In the Security tab, change the username and password to a user you created in your broker:
<img width="486" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/4d96bf8a-060a-4481-8f2d-6a0100780f37">

 
If you like, you can supply a name in the name-box. Otherwise it will use the IP-address as default
Note: The username is case sensitive as well as the password. (Normally a username is not case sensitive.)
-	Click on Done until you are back in the button+ flow.
-	Verify that the node is connected  to the broker, indicated by the green dot and the word ‘connected’:
<img width="103" alt="image" src="https://github.com/balk77/node-red-buttonplus-menu/assets/10166350/5f65c20b-a73c-4359-9842-dcf0135382ce">

  
If not, double check your configuration. Troubleshooting such an issue is beyond the scope of this document.
