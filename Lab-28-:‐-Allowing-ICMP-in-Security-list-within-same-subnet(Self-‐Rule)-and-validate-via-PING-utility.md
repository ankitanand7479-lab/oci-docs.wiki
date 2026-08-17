at 1st we need to two servers for connecting

<img width="1718" height="583" alt="image" src="https://github.com/user-attachments/assets/2101e348-d228-40bf-aaf5-759641269dde" />

And we will try to connect these two server we need public IP to log in but for connecting to another server we need private IP

So for checking the prevate IP we will check the two way communication and the command is 
```
hostname -1
```
<img width="1712" height="567" alt="image" src="https://github.com/user-attachments/assets/41a81dcf-4a25-44ba-9ac3-28285260fd2d" />

you can see the private IP of the server The same thing we do in 2nd server

so we got private for both the server and now we try to ping the command is 
```
ping host IP
```
<img width="1381" height="85" alt="image" src="https://github.com/user-attachments/assets/98e18d08-849f-4b2c-bb50-fc13d7e34e57" />

You can see that there is no connection between them

so we need to check our security list 

Click on navigation menu and click on VCN in Networking section

<img width="856" height="903" alt="image" src="https://github.com/user-attachments/assets/bee9d1d8-7115-4ffe-906c-596586433e05" />

Open the subnet In which both instance are created

<img width="1917" height="638" alt="image" src="https://github.com/user-attachments/assets/7e8a43b3-f7df-48cb-8250-645bc3587c11" />

click on security

<img width="1919" height="875" alt="image" src="https://github.com/user-attachments/assets/56aa4520-5157-4f6d-82da-a54253598fd3" />

now we have to add security list so we have to click on public subnet

<img width="1062" height="721" alt="image" src="https://github.com/user-attachments/assets/2acf0219-7d1d-412a-b02d-a9083f8b93b6" />

and then click on security

<img width="1495" height="737" alt="image" src="https://github.com/user-attachments/assets/e753cc93-051c-4599-9879-fe72619ec1be" />

when you open Default Security List for hub_vcn you will see Ingress Rules and Egress Rules

<img width="1919" height="859" alt="image" src="https://github.com/user-attachments/assets/2315b26c-b7e6-4819-a77e-a42df8a618fc" />

if we remove ICMP rule then also it is not working so we have to add IPv4 CIDR of public subnet in which you created servers

<img width="1588" height="670" alt="image" src="https://github.com/user-attachments/assets/062926db-73dc-4e80-8f97-f29f58c3f19f" />

now we can check again

<img width="1719" height="545" alt="image" src="https://github.com/user-attachments/assets/9c87dd5d-5df0-4085-96cb-2a52d1a975ad" />



