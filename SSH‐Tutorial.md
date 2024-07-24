# For Macs:
1. open terminal and type the following:
> ssh-keygen -t rsa
2. press enter to accept the default location, or chose your own by navigating to desired location
3. you can enter a desired password as needed, or you can bypass this and hit 'enter' to accept the default (no passphrase) ((this isn't recommended))
4. you now have created both a private and a public ssh key, DO NOT send your private key to anyone. This will allow someone to have complete access to your computer. If needed, send the public key. 
5. In terminal, we can SSH into GPUs using the following command:
> ssh -i ~/.ssh/id_rsa -p 44717 -L 5901:127.0.0.1:5901 spencelab@spencenquist.dyndns.org
6. You now have access to GPU2 of the spencelab, under the assumption, that someone with authorized permissions has added your public SSH key to the GPU machines. 
7. To access GPU1, in the above command, instead of 44717, the numbers should be: 24717

# For PCs
1. download and install PuTTy and PuTTYGen (PuttyGen: https://www.puttygen.com/) to your PC. (lemme know if you have a mac)
2. Run PuTTyGen and
a. Click generate
b. enter a password (passphrase) to access you ssh key
c. Click on the “Save Public Key” and “Save Private Key” buttons to save your public and private keys.
d. You will see the text starting with ssh-RSA in the Public key for pasting into OpenSSH authorized_keys file field which is located at the top of the window. Copy that entire text to your clipboard by pressing ctrl+c and paste it into a plain text file called aliyia_pubkey.pub

The tricky part is that the key i need is the one you copy from the window, NOT the key inside the saved files, although you should save those. The bit inside “Public Key for pasting…” in the picture below.

<img width="393" alt="Screenshot 2024-07-23 at 22 58 02" src="https://github.com/user-attachments/assets/5b860434-4bff-4b33-a24d-d7765fb8d523">

Then, create a dropbox or google drive or (owl)box or box folder and put the  aliyia_pubkey.pub file into it, and shoot me an email. once i have copied it into the server and emailed you back, delete that dropbox folder (but keep the key file somewhere else on your computer).

# Logging into server with PUTTY
1. IP address and port  
<img width="493" alt="Screenshot 2024-07-23 at 22 59 10" src="https://github.com/user-attachments/assets/6066da58-4fe9-4236-8955-fc18980dd481">

2. Connection -> data -> username: spencelab
<img width="477" alt="Screenshot 2024-07-23 at 22 59 35" src="https://github.com/user-attachments/assets/0bb0d3d5-adfa-4d5a-95b4-232b296b2b23">

3. SSH -> Auth -> Load in your private key file
<img width="431" alt="Screenshot 2024-07-23 at 23 00 16" src="https://github.com/user-attachments/assets/da9ccc38-76cf-4257-b9d3-91cf9611c455">

4. SSH -> Auth -> Tunnels
Source port 5902   (or 5901 or 5903)
Destination: 127.0.0.1:5902   (or 127.0.0.1:590#)
Add
<img width="467" alt="Screenshot 2024-07-23 at 23 00 39" src="https://github.com/user-attachments/assets/0debcbc5-05b7-4f6b-98d3-dc4c01186b1d">

Open should now bring you to the following window where you will type in your created passphrase and should successfully log you into spencelab:
<img width="525" alt="Screenshot 2024-07-23 at 23 00 59" src="https://github.com/user-attachments/assets/c4864fbc-aa83-4b71-b070-507eea30c04e">

Type vncserver (this shows you which tunnel you’re accessing) 
Then here it shows vncserver at :3  (since I had originally used tunnel 2, I had to go back and change this in PuTTy to make sure it was at 5903)
Then open TightVNC and connect to 127.0.0.1:5903    Connect
Password: dogobs
This is the result below
<img width="586" alt="Screenshot 2024-07-23 at 23 01 44" src="https://github.com/user-attachments/assets/b2c137c1-2f2f-41b5-8500-771d80eeb7ae">

