## For creating VCN

Click on navigation menu then networking and after that there is a option of Virtual Cloud Network in overview section

<img width="952" height="958" alt="image" src="https://github.com/user-attachments/assets/7d6cb92b-fd91-4ba2-8d07-73b63e024a0b" />

Now select a compartment in which you want to create

<img width="1315" height="910" alt="image" src="https://github.com/user-attachments/assets/115749db-7886-4c83-a51a-9af9d84ac295" />

Click on create VCN and fill all parameters After that click on create VCN

<img width="1917" height="872" alt="image" src="https://github.com/user-attachments/assets/e9bc1b89-905f-45b9-b1d1-b9a52bc5a0d8" />

## Create Subnet

for this click on Subnet option which is available in VCN you created

<img width="1031" height="867" alt="image" src="https://github.com/user-attachments/assets/7b87d949-b73b-40a9-9f88-333d5cb565b7" />

Then click on Create subnet

<img width="1217" height="677" alt="image" src="https://github.com/user-attachments/assets/59466ad8-c81e-4e65-93fc-61cb04e2b430" />

Now fill all the parameters and click on create subnet

<img width="1917" height="863" alt="image" src="https://github.com/user-attachments/assets/46ccbcbf-f628-4d64-9fe2-31ef575e97ba" />

## Create Private Subnet

Again click on create subnet then fill all the parameters and click on create subnet

<img width="1597" height="613" alt="image" src="https://github.com/user-attachments/assets/70a2b1e2-10ff-4a07-a8db-162de23dba9c" />

here we can see both subnet

## Creating security list

click on security in your VCN

<img width="1591" height="793" alt="image" src="https://github.com/user-attachments/assets/7aef6a7b-8c43-4d40-9a7d-7c03421ad4bd" />

then click on create security list

here we create security list for public so we have to fill all parameters according to this

<img width="1917" height="560" alt="image" src="https://github.com/user-attachments/assets/562c45bd-d15e-4482-b501-f4a88e5e9e93" />

after fill this we will add ingress rule and egress rule

For TCP
<img width="1891" height="607" alt="image" src="https://github.com/user-attachments/assets/5a9039fd-34db-4d14-bc7e-2cb496e098eb" />

also we have to add for ICMP

<img width="1867" height="627" alt="image" src="https://github.com/user-attachments/assets/8d98b99f-43df-4f42-880f-6227a88ad1f5" />

now we have to add rule for egress one

<img width="1880" height="612" alt="image" src="https://github.com/user-attachments/assets/ecd6bd36-972b-4ff7-8ef1-17fc2f021635" />

Now click on create security list

<img width="1917" height="732" alt="image" src="https://github.com/user-attachments/assets/cd221645-72af-4b91-99e2-0af8c00d37af" />

Now we will create sl for private one

<img width="1915" height="780" alt="image" src="https://github.com/user-attachments/assets/48f6d8d6-93cf-47df-bffd-7a3d0ced387d" />

Private and public sl created

<img width="1590" height="565" alt="image" src="https://github.com/user-attachments/assets/89d3ad7d-3a45-484e-a0b5-b146c8b07d47" />

Now add sl to public subnet

just select this and click on add security list

<img width="1915" height="881" alt="image" src="https://github.com/user-attachments/assets/4be1f5c2-ceb9-49e9-a73d-21d6701f25c7" />

And you can remove the default one also

you can add sl to private one too

<img width="1917" height="837" alt="image" src="https://github.com/user-attachments/assets/29dbe53d-5694-4fdf-95a7-3ffb195a33d3" />
 
and remove default one 

<img width="612" height="757" alt="image" src="https://github.com/user-attachments/assets/972c2c0f-a0cd-4e4d-8c8b-7a87893d63fb" />

## Create an Internet Gateway

In vcn there is an option of gateway click on that

<img width="1270" height="616" alt="image" src="https://github.com/user-attachments/assets/30d7a864-c2ce-495a-8f55-3b99d5187edb" />

now click on create internet gateway

<img width="1602" height="425" alt="image" src="https://github.com/user-attachments/assets/6f95ef8f-3022-4159-a691-50a9c4fffb60" />

fill the name and click on create gateway

you can see here gateway is created

<img width="1593" height="502" alt="image" src="https://github.com/user-attachments/assets/47939aa0-f846-489f-bedb-94cb150ecda3" />

after creating the gateway we need to create route table

click on routing and then click on create route table

<img width="1595" height="756" alt="image" src="https://github.com/user-attachments/assets/5ebf1761-3429-4a9a-8f70-c7a29c5ca980" />

fill the name

<img width="1916" height="650" alt="image" src="https://github.com/user-attachments/assets/dc47ae91-5425-4574-973f-1b2e1dcde4bd" />

click on add route rule

<img width="1917" height="415" alt="image" src="https://github.com/user-attachments/assets/c6815ea1-2226-45a7-be45-4017d9cfee48" />

now fill all the parameters and click on create

<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/df731c85-bead-4b39-9567-f7ea4ea451d6" />

you can see there are two types of route table 

<img width="1582" height="540" alt="image" src="https://github.com/user-attachments/assets/895ce8aa-0be3-47d2-8281-448758fc565e" />

now we have to to go on public subnet and then action and edit

<img width="1578" height="788" alt="image" src="https://github.com/user-attachments/assets/a01cebc2-3d74-4c20-b26e-78c336e46a03" />

and from here you can change the route table

<img width="1532" height="932" alt="image" src="https://github.com/user-attachments/assets/94e53ae7-e8e0-4622-bb88-3a044b1464ae" />

you can see here it changed 

<img width="1596" height="906" alt="image" src="https://github.com/user-attachments/assets/bc930cc6-2bec-4ead-97c0-78613a2032bf" />

now we have to create private and public instance so we created 

<img width="1592" height="562" alt="image" src="https://github.com/user-attachments/assets/d5be9068-1a1a-48b4-ae23-32da5c26970d" />

Now login into the server

<img width="822" height="516" alt="image" src="https://github.com/user-attachments/assets/d3b6f7a9-8149-4870-bb1a-122da20966b9" />

check network connectivity by ping command

here we can see that it is not working so we have add egress rule in public subnet

<img width="808" height="501" alt="image" src="https://github.com/user-attachments/assets/7464652e-b1fb-47ec-b025-a3b54d795c3b" />

after adding some rules in ingress and ingress it is working

<img width="807" height="485" alt="image" src="https://github.com/user-attachments/assets/e3547431-08b4-41a0-959b-965f2892c7b8" />

the rule is (it is in public subnet)

<img width="1596" height="722" alt="image" src="https://github.com/user-attachments/assets/743ae83e-e218-4b19-8918-060943171d9c" />

<img width="1583" height="542" alt="image" src="https://github.com/user-attachments/assets/7d0aa0a7-e715-413c-a87f-4c857360c847" />








