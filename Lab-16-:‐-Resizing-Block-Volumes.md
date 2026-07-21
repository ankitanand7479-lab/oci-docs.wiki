## When we change the Block volume first change it in console level and then putty so there are some step for it as follow

## First open block volume
<img width="870" height="783" alt="image" src="https://github.com/user-attachments/assets/f5b5791c-b1f9-4078-862a-baaae1ce9e32" />

## There is a option of edit click on that
<img width="1917" height="507" alt="image" src="https://github.com/user-attachments/assets/d897fea2-53de-4a76-870f-a21f02b6a51c" />

## you can see here the size we can increase the size only change size and go down and click on update you will see re scan command
<img width="783" height="480" alt="image" src="https://github.com/user-attachments/assets/690777d6-7eaa-4271-aebc-e5477093c78f" />

 Copy this command and will paste it into the putty

## For checking particular disk size for which the size will increase we use following command
```
lsblk -ap /dev/sdb | head -2
```
<img width="705" height="116" alt="image" src="https://github.com/user-attachments/assets/ac210b51-be66-42c3-a01f-09ddb9daf55f" />

Now we have to rescan the command so copy that command and edit that command for exact path now we have following command
```
sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1
```
<img width="860" height="140" alt="image" src="https://github.com/user-attachments/assets/7790d18b-2180-4b59-9420-ff34fd350b2b" />

And after this command we have to run 2nd command
```
echo "1" | sudo tee /sys/class/block/sdb/device/rescan
```
<img width="791" height="142" alt="image" src="https://github.com/user-attachments/assets/2534b24d-6b3b-4095-8014-57411aa250c7" />

After verifying it by lsblk we can see logical volume still not increase physical volume increase
so we need to run some command 

First we need to check partition by following command
```
   sudo parted /dev/sdb print
```
<img width="596" height="225" alt="image" src="https://github.com/user-attachments/assets/2c66349e-053a-48e8-83cf-f262c3afd354" />

We can see the size of partition 

Now for increase the partition command are 
```
 sudo growpart /dev/sdb 1
```
<img width="696" height="73" alt="image" src="https://github.com/user-attachments/assets/d1989798-9162-40d6-999f-d187ff07d5c5" />

For verify it is increase or not
```
sudo parted /dev/sdb print 
```
<img width="612" height="242" alt="image" src="https://github.com/user-attachments/assets/edbcccc0-2339-4ba3-b587-3c4b5b433dcc" />

Now we can check it by lsblk
<img width="860" height="140" alt="image" src="https://github.com/user-attachments/assets/7790d18b-2180-4b59-9420-ff34fd350b2b" />
now we can see that partition is increased

## checking logical volume we have to run following command
```
     lvdisplay -am /dev/mapper/vg_u01-lv_u01
```
<img width="698" height="521" alt="image" src="https://github.com/user-attachments/assets/20b10836-7bbe-421a-a31a-9139d83ec886" />

LV(logical volume) still not increase so for follow some steps as follow below

## we have to resize the physical volume
so the command is 
```
     pvresize /dev/sdb1
```
<img width="816" height="100" alt="image" src="https://github.com/user-attachments/assets/6e9c440a-6b92-4b8d-9c12-7b8db1875538" />

Now we will check what showing ryt now by command 
```
pvdisplay /dev/sdb1
```
<img width="671" height="261" alt="image" src="https://github.com/user-attachments/assets/287d549a-6b9f-4b86-8835-b6ca3ceeab92" />

## Now for increase the logical volume run this command
```
    lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01
```
<img width="1158" height="80" alt="image" src="https://github.com/user-attachments/assets/9501e36e-0839-425b-8c62-439106c31b3a" />

We can see noe lv increased or not by lsblk

By running df -h command yoy will see it still showing old value

Now for this we have to run the command for resizing file systen
```
    resize2fs /dev/mapper/vg_u01-lv_u01
```
<img width="875" height="142" alt="image" src="https://github.com/user-attachments/assets/19fe0f2a-f995-4809-a1a2-721f4033a48c" />

It is for EXT4

Now you can check it by df -h 
<img width="890" height="285" alt="image" src="https://github.com/user-attachments/assets/f1d7fa28-e3e8-4871-bd14-371a98911971" />



