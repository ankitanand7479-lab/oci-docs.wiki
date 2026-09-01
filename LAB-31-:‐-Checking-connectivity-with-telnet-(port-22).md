We have to create a private and a public instance so we create two instance.Here I terminate previous instance

<img width="1917" height="882" alt="image" src="https://github.com/user-attachments/assets/36e4a581-f79f-4a40-ab4f-9eda029e8e53" />

And now if we want to connect this to server then see this is not working

Here i tried to connect private server so we write ip of private subnet

<img width="812" height="515" alt="image" src="https://github.com/user-attachments/assets/44261613-7d09-4863-994e-f2aba1a638f3" />

As this this is not working so we have to made some changes in security list so for this we have to click on VCN then private subnet then security and after this we have to change this rule

<img width="1917" height="867" alt="image" src="https://github.com/user-attachments/assets/1d2a9100-ee7e-47b3-9dfb-fd9365f8c921" />

<img width="1917" height="730" alt="image" src="https://github.com/user-attachments/assets/2c9c6ae5-6f97-4459-8081-b78cdaa29efa" />

<img width="1917" height="842" alt="image" src="https://github.com/user-attachments/assets/a8d703bc-12da-45fa-8212-9eafa7e11995" />
now we have to click on security list for private subnet-hub_vcn

and then security rules

<img width="1603" height="848" alt="image" src="https://github.com/user-attachments/assets/d0683243-54b1-4c70-8906-6cc2ac4afb70" />

Now we need to add the ingress rule

<img width="1917" height="897" alt="image" src="https://github.com/user-attachments/assets/e4c3b9f7-6adf-4c8f-a253-094b6159a07d" />

And we need to add egress rule too

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/6f8c2733-11e2-4dce-a266-a0581399d53b" />

so now rule is added and we are going to check again it is working or not

this is how we check the connectivity but it show 0% packet loss

<img width="795" height="90" alt="image" src="https://github.com/user-attachments/assets/d30a2bfc-590a-4df7-93c7-2b734fb565b4" />

to check the connectivity with the help of Telnet command we have to check telnet command is install or not for checking just type 

telnet

<img width="810" height="581" alt="image" src="https://github.com/user-attachments/assets/a638594b-0b11-4de3-a839-500b8458d339" />


And if it show command not found then you have to install telnet first and for this command is 
```
yum install telnet
```
Now we can see here we successfully install telnet

<img width="1901" height="700" alt="image" src="https://github.com/user-attachments/assets/690176bc-e2d2-4d58-90bc-cb5b87bdfa1f" />

now try to connect using telnet and here it show it is connected

<img width="542" height="116" alt="image" src="https://github.com/user-attachments/assets/8cf9e540-67db-4468-92c9-1089f5671a5a" />




