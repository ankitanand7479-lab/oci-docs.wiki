# Region

## A geographic area containing one or more data centers.

<img width="1486" height="768" alt="image" src="https://github.com/user-attachments/assets/7ea14a39-6ed0-4751-a55b-e922430e90b5" />


# AD

## AD(Availability Domain) group of data centers within a region.It is required to have at least 1 AD and maximum 3 AD in a data centre.

All 3 AD should be in differet areas with different powersupply,networking and also we have to see if disaster occur in one place then other two should be safe

# FD

## A logical grouping of hardware within an AD.Protection against hardware failures.Every AD have 3 FD such that if one server have problem other servers can still perform.