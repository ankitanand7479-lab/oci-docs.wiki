we will create a folder in which we store key and with the help of that key we will log in in to the instance which is in the private subnet

<img width="522" height="63" alt="image" src="https://github.com/user-attachments/assets/b778b0b4-299c-4f66-8197-f2f81a39c155" />

then we need to enter in to the keys folder

<img width="837" height="40" alt="image" src="https://github.com/user-attachments/assets/4f5ac015-1418-425f-9695-50857d7c56b5" />
we have to create one file in key folder in which we store the private key in pem formate
```
vi privatekey.pem
```
<img width="812" height="482" alt="image" src="https://github.com/user-attachments/assets/c1ed6393-3b62-42c8-9ea0-1289a76e7733" />

now we will open  prvate key in notepad which we downloaded previous copy it and paste it 

<img width="825" height="518" alt="image" src="https://github.com/user-attachments/assets/4b55c22b-490c-4ecf-88b1-a4f26b0bb092" />

now here we see there is a key created

<img width="805" height="82" alt="image" src="https://github.com/user-attachments/assets/5bb949ed-414d-4e71-a084-4699e28f98fd" />

now we need to change the permission
```
chmod 600
```
<img width="666" height="95" alt="image" src="https://github.com/user-attachments/assets/00ba8e49-6ba8-4cd1-9f96-d0dd0d78f22a" />

now we will try to log in command is 
```
ssh -i /root/keys/privatekey.pem opc@10.0.1.79
```
<img width="802" height="57" alt="image" src="https://github.com/user-attachments/assets/21aa0394-711a-49bb-a637-9cc50e77c597" />
 here we can see we are in amazon server


