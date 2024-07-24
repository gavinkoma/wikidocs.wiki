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
8. If you do not want to type in this command every time, we can create an alias. Your Mac terminal sources a file everytime that it is opened. It is likely, .zshrc. In this file, we can add the following two lines.
>alias enter_gpu2="ssh -i ~/.ssh/id_rsa -p 44717 -L 5901:127.0.0.1:5901 spencelab@spencenquist.dyndns.org" 
>alias enter_gpu1="ssh -i ~/.ssh/id_rsa -p 24717 -L 5901:127.0.0.1:5901 spencelab@spencenquist.dyndns.org"
9. Now, instead of typing the full command, you will be able to enter "enter_gpu1/2" and enter the desired computer system needed. 








