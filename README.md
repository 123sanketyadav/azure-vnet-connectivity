# azure-vnet-connectivity
Azure VNet Connectivity using VNet Peering
Project Overview

This project demonstrates how to establish secure and private communication between two branch offices using Azure Virtual Network Peering.

Two Azure Virtual Networks (mynetwork1 and mynetwork2) are created in different regions, each containing one subnet. Virtual machines are deployed in both VNets to test connectivity between the networks.

 Objective
Create two Azure Virtual Networks
Create subnets in each VNet
Configure VNet Peering
Deploy test Virtual Machines
Verify connectivity between both networks
🛠️ Services Used
Azure Virtual Network (VNet)
Azure Subnet
Azure Virtual Machine
Azure VNet Peering
Network Security Group (Optional)
📂 Architecture
Branch Office 1                    Branch Office 2
----------------                    ----------------
VNet: mynetwork1                    VNet: mynetwork2
Subnet: subnet1                     Subnet: subnet2
VM: vm-network1  <----Peering---->  VM: vm-network2
Step-by-Step Implementation
Step 1: Create Resource Group
Open Azure Portal
Search for Resource Groups
Click Create
Enter:
Resource Group Name: RG-VNet-Connectivity
Region: Any preferred region
Click Review + Create
Step 2: Create Virtual Network - mynetwork1
Go to Virtual Networks
Click Create
Configure:
Name: mynetwork1
Address Space: 10.0.0.0/16
Subnet Name: subnet1
Subnet Range: 10.0.1.0/24
Click Create
Step 3: Create Virtual Network - mynetwork2
Create another VNet
Configure:
Name: mynetwork2
Address Space: 10.1.0.0/16
Subnet Name: subnet2
Subnet Range: 10.1.1.0/24
Click Create
Step 4: Configure VNet Peering
Peer mynetwork1 to mynetwork2
Open mynetwork1
Select Peerings
Click Add
Configure:
Peering Link Name: peer1
Remote Virtual Network: mynetwork2
Allow Virtual Network Access: Enabled
Click Add
Peer mynetwork2 to mynetwork1
Open mynetwork2
Select Peerings
Click Add
Configure:
Peering Link Name: peer2
Remote Virtual Network: mynetwork1
Allow Virtual Network Access: Enabled
Click Add
Step 5: Deploy Virtual Machines
VM in mynetwork1
VM Name: vm-network1
VNet: mynetwork1
Subnet: subnet1
VM in mynetwork2
VM Name: vm-network2
VNet: mynetwork2
Subnet: subnet2
Step 6: Test Connectivity
Connect to both VMs using RDP/SSH
Find private IP addresses of both VMs
Run ping command:
From vm-network1
ping <Private-IP-of-vm-network2>
From vm-network2
ping <Private-IP-of-vm-network1>

Successful replies confirm VNet connectivity.

✅ Expected Outcome
Both VNets communicate privately using Azure backbone network
Secure communication without public internet
Successful ping/connectivity test between both VMs
📘 Learning Outcome

After completing this lab, you will understand:

Azure Virtual Network creation
Subnet configuration
VNet Peering setup
Inter-network communication in Azure
Connectivity verification methods
