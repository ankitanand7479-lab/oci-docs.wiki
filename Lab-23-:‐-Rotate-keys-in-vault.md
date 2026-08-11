Rotate key means you can set a time period after a period of time the new key will generate and it will lock your data or it will encrypt your data. If we change the key it will not harm your thing whatever we save in particular vault

Benifit:- If we rotate the key that particular key anyone have right now is of no use anyone cannot use and access the vault.So for the safety of the services or the safety of the pssword for the keyand for the thingssaved in the vaults we just rotate the key after a perion of time

How can we do it??

Go into the particular vault you want to click on the 3 dot and click on rotate key

<img width="1919" height="858" alt="image" src="https://github.com/user-attachments/assets/a38be9cf-c5de-4e09-800a-ebc7394446fe" />

click on rotate key option

<img width="1540" height="901" alt="image" src="https://github.com/user-attachments/assets/65914c25-bfb9-44ce-9bf2-09c90d3ad815" />

After rotation key it shows enable and it rotates 

Now click on 3 dots and there is a option of view key details. If you click here there you will see the version click on that you will see the key

<img width="1573" height="769" alt="image" src="https://github.com/user-attachments/assets/ccafe6fe-6df7-4bcf-b436-e8c1ffef6cae" />

<img width="1594" height="812" alt="image" src="https://github.com/user-attachments/assets/8efbe97a-0c85-4824-96a8-201e3c8f7007" />

so whatever services we are using the keys there are two option available in the oci 
1:- Oracle managed key
2:- Customer managed key

1- Oracle managed key :- it means the key will managed by orcle itself and there is a guarantee from oracle to give you assurance that there is no dat theft

2- Customer managed key :- In this case we need to create the specific key and we will replace that particular key with the oracle managed key

##  Encrypt Block volume with Custom managed keys

There is an option of Encryption key in block volume click on that

<img width="1918" height="877" alt="image" src="https://github.com/user-attachments/assets/6761eadc-346b-4d95-8554-5f7a64e9dc82" />

Click on assign

<img width="1556" height="892" alt="image" src="https://github.com/user-attachments/assets/bee417d4-1217-4265-abd5-642224c4d1b3" />

now select the vault and select the key

<img width="1547" height="883" alt="image" src="https://github.com/user-attachments/assets/df0d2b00-541d-4fa0-8dee-156ef9a0987c" />

and click on assign

<img width="1572" height="762" alt="image" src="https://github.com/user-attachments/assets/7c4084b5-22c5-43ad-8a28-9c734a5ee722" />


## Encrypt Boot volume with Custom managed keys

The same way we did in block volume we will do in boot volume too

<img width="1531" height="861" alt="image" src="https://github.com/user-attachments/assets/d14460c0-6492-4094-9d07-bcc221d59f00" />

and click on assign

when we click on assign we get an error msg 

<img width="1587" height="269" alt="image" src="https://github.com/user-attachments/assets/040f4a1c-c96f-41a5-a0d0-598ade13fcb8" />
 
So we need to create a policy 

click on Identity & Security and then policy

and create a policy as below

<img width="1914" height="872" alt="image" src="https://github.com/user-attachments/assets/8d907f56-c9ca-4e93-b40b-7dab55417644" />

 write Policy Builder statement as below

```
Allow service blockstorage to use keys in compartment hub_compute_and_storage_compartment
```

<img width="1903" height="756" alt="image" src="https://github.com/user-attachments/assets/b57565bb-9135-4c22-826b-b063a4d39953" />

now again we try to assign as we did 

<img width="1567" height="696" alt="image" src="https://github.com/user-attachments/assets/3ecdef56-7aa7-4674-bc4d-90feefad2294" />

here we did it

## Encrypt object storage with Custom managed keys

Click on navigation menu then click on storage then in the section of object storage click on bucket

<img width="1919" height="839" alt="image" src="https://github.com/user-attachments/assets/a1fa7b83-8cf4-4197-bc7b-01f0f954ac5f" />

then click on bucket you created and in Encryption key section click on assign key

<img width="1594" height="714" alt="image" src="https://github.com/user-attachments/assets/fd9f3ce1-27fb-4df8-9701-2cb63945684f" />

after that fill all parameters and click on assign

<img width="1537" height="863" alt="image" src="https://github.com/user-attachments/assets/19332bdf-4d7a-4759-b13a-d7ae367514cb" />

