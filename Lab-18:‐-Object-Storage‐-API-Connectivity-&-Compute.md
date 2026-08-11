Step 1 :- Convert file in zip file
 First we will create the directory for crating the files

<img width="808" height="512" alt="image" src="https://github.com/user-attachments/assets/cab16e68-85b2-4df4-ae8e-47bfde242536" />

Next we will go into that particular folder

<img width="562" height="97" alt="image" src="https://github.com/user-attachments/assets/bc44ffaf-625c-4ade-b98e-4385abd674c4" />

again we creat a file in that folder using
```
touch 
```
<img width="569" height="84" alt="image" src="https://github.com/user-attachments/assets/be8a9ffb-d657-4839-856e-e70225070485" />

now we go in to the home and run the command 'ls -lrth' we will there is a folder 

<img width="479" height="125" alt="image" src="https://github.com/user-
attachments/assets/70234c31-6db9-41d6-8379-13cdf352f3dc" />

Next we convert this particular file into zip file in linux we call it tar file the command is 
```
tar -cvf scripts08082026.tar scripts
```
<img width="834" height="151" alt="image" src="https://github.com/user-attachments/assets/d367d2b3-2762-4234-9572-f70dcf61a38d" />
 here we can see we made a tar file

next we will run the same command and we will create some more tar files 

and run the command ls -lrth
you will see there are 4 tar file

<img width="697" height="189" alt="image" src="https://github.com/user-attachments/assets/b3a3fb7e-c464-4f32-a9f5-8215c2db1dfa" />

now we will try to send any tar file to the bucket
```
oci as object put -bn bucket-1 --file  scripts08082026.tar
```
when we run this command it will show error because when we create it in the console it knows where we create the bucket but when you are try to send your data from backend we have to specify that where we create a bucket

so there is a application oci cli package we need to install that first so there is command for that
```
 sudo dnf install python3
```
<img width="1081" height="1048" alt="image" src="https://github.com/user-attachments/assets/25a58639-32b1-4199-a8da-dca8b53aa973" />

we also have to install python package installer
```
 sudo dnf install python3-pip
```
Next we will install OCI cli
```
python3 -m pip install oci-cli --upgrade
```
<img width="1577" height="1115" alt="image" src="https://github.com/user-attachments/assets/9a11c74e-b846-4c8b-a07c-ab76f874806f" />

now we need to check version by 
```
oci --version
```

<img width="426" height="65" alt="image" src="https://github.com/user-attachments/assets/f4ae6c46-43f8-4eb2-a346-7736c784fb28" />

again we will try to send our file into the bucket 
```
oci os object put -bn bucket-1 --file scripts01012025.tar
```
<img width="852" height="71" alt="image" src="https://github.com/user-attachments/assets/2fb4f6a8-ade2-4f7f-a38c-e3c08736db46" />

we get an error and after the enter yes then no

when you enter no it asking to enter a location so Always enter default location so just hit enter

then it asking you OCID 

<img width="1141" height="484" alt="image" src="https://github.com/user-attachments/assets/308dfaa2-4c84-460a-8066-5b5b1e2fc3f0" />

OCID no. is in your prifile

<img width="1919" height="954" alt="image" src="https://github.com/user-attachments/assets/b076a96e-5b58-43f5-8840-e829b49af6ba" />

then enter your Tenancy OCID for tenancy ocid go on your profile 

<img width="1919" height="646" alt="image" src="https://github.com/user-attachments/assets/e9b92e6a-c896-4e92-a9d1-bdcd5e477083" />

Next enter your region or name

<img width="1704" height="627" alt="image" src="https://github.com/user-attachments/assets/d99f1d7f-e459-4c99-a7e2-97430558f80b" />

you can get region by clickin on your region

<img width="1917" height="676" alt="image" src="https://github.com/user-attachments/assets/b437e481-5b84-459d-bca5-6b7a7de84bde" />

enter your region no.

<img width="1525" height="48" alt="image" src="https://github.com/user-attachments/assets/19e47b8b-fa70-486a-af32-6bb88615f13a" />

then it asking for new api

if you want to key pair then type y

<img width="1423" height="41" alt="image" src="https://github.com/user-attachments/assets/3fdf0867-5e8f-44da-b6ba-347e745af72d" />

always go with the default one so just hit enter

again hit enter

<img width="677" height="54" alt="image" src="https://github.com/user-attachments/assets/7a8fe0fc-9b01-4f58-aae0-db3264599f1a" />

then it is asking name for your key ant it is also suggesting you so just hit enter

<img width="1034" height="53" alt="image" src="https://github.com/user-attachments/assets/4e47a6fd-6fa9-40fc-8049-549b870803c7" />

then enter your passphrase always write this on your notepad or somewhere because when you are writing in this it will not showing. Write default password "N/A"

<img width="693" height="29" alt="image" src="https://github.com/user-attachments/assets/595c0930-b964-4dee-bb30-3934f86673c9" />

then repeate that code

<img width="700" height="66" alt="image" src="https://github.com/user-attachments/assets/d6dafd8e-008a-409c-a10c-62d3d037ca05" />

then we enter command y

<img width="1561" height="283" alt="image" src="https://github.com/user-attachments/assets/029c870b-caec-4f70-af42-a06fc0651595" />

now we will go in to the .oci folder the command is 
```
 cd /home/opc/.oci
 
```
<img width="498" height="43" alt="image" src="https://github.com/user-attachments/assets/42aff548-bead-45a5-990f-f74d14331a6e" />

next we will run ls -lrth and we will see there is the key which we have created just now

<img width="654" height="125" alt="image" src="https://github.com/user-attachments/assets/c5be4e3f-104d-4dab-a04c-07100d7450b9" />

next we will see what we have in config file we will run cat command you will see what you shared

<img width="1258" height="189" alt="image" src="https://github.com/user-attachments/assets/ab06bf8a-5851-4a6c-842c-a85229217363" />

when we create the config file we always go to the bucket and we can check that whatever details we provide while creating the configuration is right or not

next thing we will see what is in the public key. si this is the public key we created in the particular vm for the bucket

<img width="672" height="220" alt="image" src="https://github.com/user-attachments/assets/d538a77b-039f-4ddb-8bef-d22077f1bbb6" />

now you need to open user and there is an option of api key

<img width="1919" height="478" alt="image" src="https://github.com/user-attachments/assets/ebcc50df-2546-4214-904a-5facb36cacfc" />

click on api key the add api key

<img width="1540" height="677" alt="image" src="https://github.com/user-attachments/assets/506eb4a3-99b2-4586-a950-163e0669306e" />

if you here you will get 3 option we already genrate this but we cannot select from there so here we will select paste option and paste api key from putty
<img width="745" height="202" alt="image" src="https://github.com/user-attachments/assets/ab25e9f2-6f16-44cd-9e0f-f0f98564c066" />

<img width="1539" height="903" alt="image" src="https://github.com/user-attachments/assets/e2d6ba59-96ff-47b2-b99b-e6f24ca986e6" />

now click on add and you can see all the details here

<img width="1528" height="864" alt="image" src="https://github.com/user-attachments/assets/02981f13-41de-4c83-b0e1-8a37b17afa7a" />

we have successfully linked our bucket to the server

now we again try to share object

if you get error then create object-storage-policy in the particuar compartment in which you have object storage

we can check whatevr we send object in putty it is in the bucket or not

<img width="1919" height="870" alt="image" src="https://github.com/user-attachments/assets/53bc28b8-b109-4524-b2d4-33f10f19ee27" />

here we can see it







