## Steps for creating block volume with backup

## Step 1 Click on navigation menu then click on storage then block storage

<img width="811" height="747" alt="image" src="https://github.com/user-attachments/assets/343d5a3a-4682-401d-a028-f9e500fc2f1f" />

## step 2 Now fill all requirements 

<img width="1883" height="746" alt="image" src="https://github.com/user-attachments/assets/c66dd86d-9f40-4add-8ce7-d46a6827f849" />
always check your instance if you have instance in AD1 then you have to select Ad1 in availabilty domain.You also have to adjudt your volume size and performance

<img width="1065" height="643" alt="image" src="https://github.com/user-attachments/assets/1559ce57-ee1b-43dd-bcc3-a19160bc4ace" />

## step 3 Scroll down there is a Backup policies select backup policies compartment same as above

<img width="547" height="477" alt="image" src="https://github.com/user-attachments/assets/c3beba6d-4532-4e0b-a914-70783c6f2bfb" />

## you can see block volume is created

<img width="1591" height="833" alt="image" src="https://github.com/user-attachments/assets/c5641843-1f2b-4af4-884c-2e8c856e7fd7" />


## step 4 when you click on select backup policy you will see 3 option

<img width="818" height="385" alt="image" src="https://github.com/user-attachments/assets/3b21547b-312d-4a36-9105-e9b7e39359ad" />
if you click on any one of them you will see description

## step 5 Now click on create block volume

<img width="898" height="445" alt="image" src="https://github.com/user-attachments/assets/735bf0a3-ad45-4e5d-a373-13685a0363ed" />

## How we can attach it to the instance

## step 1 There is a option of attached instance click on this if you click on this the again click on attach instance

<img width="380" height="335" alt="image" src="https://github.com/user-attachments/assets/7c06aa64-8530-40fb-890a-efe049da28af" />

<img width="1196" height="492" alt="image" src="https://github.com/user-attachments/assets/3bdd1daf-111e-4953-b262-12aad0ff8a2d" />

after thed there is 2 option 1-iSCSI( is attached to any type of instance excep windows) 2-Paravirtualized(attached only to the oracle)

## step 2 scroll down you will get instance select your instance

<img width="1422" height="412" alt="image" src="https://github.com/user-attachments/assets/280a44f5-e7be-4005-afb9-6e4c382c8b72" />

## step 3 click on the option attach

<img width="581" height="405" alt="image" src="https://github.com/user-attachments/assets/2dfd45bd-0ff8-4794-ae5b-27a188b30b7b" />

## now we have to run the iSCSI command for that we have to open putty first and run lsblk command
lsblk(it is a command for list of blobk volume)

<img width="820" height="506" alt="image" src="https://github.com/user-attachments/assets/e86403dc-ee52-48f4-943c-0a097867e1ea" />

you will see after running this command that only block volume is present and for attaching block volume follow given steps

## open instance click storage 

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/03376349-8f8e-4194-a261-17e7bd868772" />

## there is 3dots in block volume you can see iSCSI commands and information click on this and you can see commands for connect and disconnect

<img width="1527" height="792" alt="image" src="https://github.com/user-attachments/assets/f6ee2052-64e0-46cb-a441-6a65c8db5e50" />

## now copy the connected command and paste it in to the putty 

<img width="820" height="495" alt="image" src="https://github.com/user-attachments/assets/ae3e13b6-5ef8-4436-9f83-4dc5158aaa81" />

## after running this command and again run lsblk command you will see 

<img width="1437" height="310" alt="image" src="https://github.com/user-attachments/assets/16170ab1-b0f1-485b-8d8d-08d8a6f0fca3" />

## run the command df -h it will show volume if it is not showing then you have to mount this volume for use

<img width="825" height="510" alt="image" src="https://github.com/user-attachments/assets/7f4d1bbd-2842-4fa6-b261-d02feed8e3e4" />

# Mounting block volume to command

## run some command for mounting
 first formate disk
```
    fdisk /dev/sdb
```
<img width="806" height="517" alt="image" src="https://github.com/user-attachments/assets/2b993a16-9d5f-4030-b831-8caa2a320337" />

## 




