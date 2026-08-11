Vault :- It is a secure place you keep your things 
In terms of cloud we have created so many key there are so many passwords we have to save from other people
It is use for encrypt data and rotating key too

Encryption means :- it is a machine language no human can read this.Only we can access the volt if we have particular key

There are two types of key in terms of oci hardware and software key

Hardware key :- It is used on the data centreits a physical key which we use on the physical data centre like a bank locker

Software key :- THe service vult which we created in the oci we can use the software key we can restrict the particular we can lock the vault no one can access

## How we create vault in oci

Click on navigation menu then identity & security and then there is an option of vault

<img width="1919" height="844" alt="image" src="https://github.com/user-attachments/assets/ccd5d36d-8cfc-423c-9802-d60e60b38142" />

Click on create vault we have to create vault in the same compartment where we create instance and where we create storage

<img width="1919" height="887" alt="image" src="https://github.com/user-attachments/assets/aae81697-8284-4fb4-a651-f1dd016bd477" />

and it is creating

<img width="1900" height="839" alt="image" src="https://github.com/user-attachments/assets/6bd106cb-95e5-4b8b-8deb-efcf821f02cb" />

Now we will create a key

Go into the test vault,Click on the master encryption keys and there is a option of create key just click on that

<img width="1916" height="877" alt="image" src="https://github.com/user-attachments/assets/11017adb-eb5b-4a99-85ab-e9d0bb4da1d8" />

after click on there are two types of protection mode

HSM and Software

HSM means hardware key and softwarekey means softkey which we use right now

Select software protection mode

now there are three types of key shape

1:- AES:- It is use for Encrypt and decryt.If we choose this we have to use only one key for encryption and decryption both. It is an example of homoenous key

2- RSA :- It has two key and its is a key pair the public key and private key. It is an example of heterogenous key

3- ECDSA :- It is not enrypt or decrypt your is just only take the signature or verification for entering any services in which we attach it

Key shape length shows the size of particular key or strength you can say

Right now we will select AES and click on the create key

<img width="1918" height="877" alt="image" src="https://github.com/user-attachments/assets/a98e3a19-c119-426e-83f1-b3849ffcbd2b" />



