For detaching we have to follow the steps from down to upwards when we attach the block volume 

## So the lst step we did is mounted the block volume directory so we have to unmount this 

command for unmounting 
```
umount /uo1
```

<img width="611" height="272" alt="image" src="https://github.com/user-attachments/assets/77b640cb-12a5-4e98-afbe-e01b03aaf162" />


Again we will run the command and we will check that it is still showing mounted or not
```
lsblk
```
Earlier it showing mounted to u01 but now it is not showing that it is mot mounted to u01 so we have successfully unmount to u01
We can also check it by 
```
df -h
```
It is widely used always check by this command

## Now go to the console

we will go into the particular instance in which we have attach this block volume

Click on storage and you can see there the block volume

<img width="1919" height="913" alt="image" src="https://github.com/user-attachments/assets/2d36c76a-40e5-4d05-b163-4417c3c0946d" />

Click on 3 dots there is iSCSI commands click there

<img width="1528" height="429" alt="image" src="https://github.com/user-attachments/assets/dbf6c8f8-08f7-4ad1-b6c2-30fc774dbe4c" />

There is a connect command and disconnect command

<img width="1539" height="884" alt="image" src="https://github.com/user-attachments/assets/04218684-2256-48bc-97ff-1e33ec6060f8" />

Copy disconnect command and run this command in putty we can see here output is successful

<img width="1418" height="77" alt="image" src="https://github.com/user-attachments/assets/f3b13eb2-e1ee-4224-89e2-632d804e662a" />

Now again we will check it by 
```
lsblk
```

<img width="593" height="198" alt="image" src="https://github.com/user-attachments/assets/4c0887e1-88ea-4d17-8a3c-563e83ad1c2e" />

and we can see it not showing any type of block volume as there is no 'sdb' it mean it detach from here

While attaching we just went it to the 'fstab' file and we just paste a line there now we will again go in to the fstab file and we will remove that particular line. Command is 
```
vi fstab
```
<img width="1627" height="718" alt="image" src="https://github.com/user-attachments/assets/1b22a89a-fc72-4d43-9b95-f04eb430c685" />

Remember you have to move you directoty whr fstab is present

Now in fstab just remove the particular line wrote during attaching


The last step we have to do is we have to go in block volume it showing the attach block volume here

Click on the 3dot and there is a option of detach click there and detach the block volume
