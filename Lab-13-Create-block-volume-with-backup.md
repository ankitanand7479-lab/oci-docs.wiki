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

## now run m for help
<img width="757" height="773" alt="image" src="https://github.com/user-attachments/assets/62e9e707-3d9a-4ff3-8f7e-8975b4a7269a" />
it will show what step you wnt do do next

## now next step is to do partition for that we have to type n as shown after typing m
<img width="660" height="127" alt="image" src="https://github.com/user-attachments/assets/edbc495f-1b6e-4a9a-9554-91ccd19aad9d" />

## it is asking which type of partition you need we have to choose primary so type p for that when we hit enter it will ask partition no. by default it is 1 so we will go default
<img width="505" height="85" alt="image" src="https://github.com/user-attachments/assets/3a92cb9f-f37b-4270-bd38-fba1d549fdcb" />

## now enter 2048 bits 
<img width="911" height="47" alt="image" src="https://github.com/user-attachments/assets/286e5841-016b-4b06-8c10-90f3f79e42d3" />

## now hit enter it will take it default and you will see new partition is created
<img width="918" height="116" alt="image" src="https://github.com/user-attachments/assets/1eaab8b2-2d17-481f-aec3-c31d226dd83b" />

## now write w 
<img width="577" height="142" alt="image" src="https://github.com/user-attachments/assets/23d8bfca-adc0-4941-b0ce-fce911124ecc" />

# now we have to create physical volume for that we have to run command as follow
```
    pvcreate /dev/sdb1
```
<img width="597" height="93" alt="image" src="https://github.com/user-attachments/assets/97ac6451-59c8-4916-950a-f61f2bc5eb38" />

for cross check it is created or not we have to run a command
```
pvdisplay /dev/sdb1
```
<img width="675" height="286" alt="image" src="https://github.com/user-attachments/assets/d738db77-a67d-403c-b362-0678e6e89dee" />

now we will see physical volume after running this command

<img width="665" height="280" alt="image" src="https://github.com/user-attachments/assets/df831613-d0aa-408f-9440-b089bc0056f9" />

## now create physical volume group
```
vgcreate vg_u01 /dev/sdb1
```
<img width="600" height="91" alt="image" src="https://github.com/user-attachments/assets/2d07e505-428b-477f-87da-60dfc40a3eb0" />

for see it is created or not 
```
   vgdisplay vg_u01
```
<img width="695" height="462" alt="image" src="https://github.com/user-attachments/assets/ca36ef4f-ef88-4f63-9692-c383cd24ec52" />

now create logical volume and map it to our volume group
```
 lvcreate -l 12799 -n lv_u01 vg_u01
```
<img width="770" height="72" alt="image" src="https://github.com/user-attachments/assets/5d812f36-49a6-4967-b675-0e862978eb6f" />

for check the size of created lv run lsblk command

<img width="655" height="248" alt="image" src="https://github.com/user-attachments/assets/02fb1cb0-e6f1-420a-9c69-7ea828bc711b" />

there is one more command for looking particular logical volume
```
 ls -l /dev/mapper/vg_u01-lv_u01
```
<img width="762" height="60" alt="image" src="https://github.com/user-attachments/assets/a1c5030a-96e2-42c1-b400-7da08fe133e0" />

## now format the logical volume using following command
```
mkfs.ext4 /dev/mapper/vg_u01-lv_u01 
```
<img width="918" height="343" alt="image" src="https://github.com/user-attachments/assets/a814de42-8ced-4e6f-8a06-5f61e521c9ac" />

create a directory and mount logical volume
```
mkdir /u01
```
now mount the file system
```
mount –t ext4 /dev/mapper/vg_u01-lv_u01 /u01
```
<img width="485" height="46" alt="image" src="https://github.com/user-attachments/assets/d8fde0c3-77f7-4f3d-a6d0-27db14f6d04f" />

for permanently mount command follow the command
```
  vi /etc/fstab
```
<img width="937" height="703" alt="image" src="https://github.com/user-attachments/assets/6684343c-f6a4-4c13-a16a-eb68313ba460" />
this page will open

for edit this page press Shift and i
after that write command as below
```
     /dev/mapper/vg_u01-lv_u01  /u01  ext4  defaults,_netdev,nofail 0 2
```
and press enter after enter press Esc botton and write a command as below
```
 :wq!
```

after mount we can check if it mount properly or not by use of command 
```
  mount -a
```
<img width="820" height="342" alt="image" src="https://github.com/user-attachments/assets/fd6ffefc-453f-44f6-bde9-a8a81367117d" />
hera we can see

and after that reboot the server by "sudo su - root" command and check 
<img width="783" height="327" alt="image" src="https://github.com/user-attachments/assets/3407e433-fa37-4b2c-a16b-32338d0066ef" />







