## Mega Lab "CCNA" Practice Part 1 Subnetting ##
This is a simple hands-on project I created while studying for the CCNA certification. 

## 🧠 Project Overview ##
This project demonstrates subnetting a larger network into smaller subnets to assign IP ranges to each department within a company building. 
The goal is to organize the network by allocating appropriate subnet sizes using subnetting instead of VLANs .

 

##  📘 Scenario ## 
 A company has 4 departments located on different floors: IT, HR, Sales, and Accounting. The number of users in each department is as follows: 
 
IT: 50 users          

HR: 34 users          
                     
Sales: 25 users          
                      
Accounting: 10 users  

192.168.1.0/24     The following subnet has been reserved to provide 245 IP addresses.
Your task is to subnet this large network into smaller subnets and allocate one subnet to each department accordingly.The goal is to separate the departments using subnetting instead of VLANs.

## ✍️  Step-by-step solution ##


IT Department : 50 + 2 " network id + broadcast id " = 52 ------> 64 

- INCREMENT VALUE:
  | 128      |  64      |  32      |  16      |   8      |  4       |  2       |  1       |
  |----------|----------|----------|----------|----------|----------|----------|----------|   
  |          |    1     |     0    |    0     |     0    |     0    |     0    |       0  |

- SUBNETMASK:
  32 - 6 = 26 
  Therefore, the subnet mask for this network is : /26 
 
- NETWORK ID : 
  192.168.1.0/26 
 
- BROADCAST ID :
  ```
  192.168.1.0/26 
          64   +    "increment value" 
          
  192.168.1.64 =      "Next Network ID"
  ```
  192.168.1.63        "Broadcast ID"

_____________________________________________________________________                  
HR Department : 34 + 2 " network id + broadcast id " = 36 ------> 64
  
- INCREMENT VALUE:
  | 128      |  64      |  32      |  16      |   8      |  4       |  2       |  1       |
  |----------|----------|----------|----------|----------|----------|----------|----------|   
  |          |    1     |     0    |    0     |     0    |     0    |     0    |       0  |

- SUBNETMASK:
  32 - 6 = 26 
 Therefore, the subnet mask for this network is : /26 
 
- NETWORK ID : 192.168.1.64/26 
 
- BROADCAST ID :192.168.1.127        

_________________________________________________________________________                   
Sales Department : 25 + 2 " network id + broadcast id " = 27 ------> 32 

- INCREMENT VALUE:
  | 128      |  64      |  32      |  16      |   8      |  4       |  2       |  1       |
  |----------|----------|----------|----------|----------|----------|----------|----------|   
  |          |          |     1    |    0     |     0    |     0    |     0    |       0  |

- SUBNETMASK:32 - 5 = 27 
  Therefore, the subnet mask for this network is : /27 
 
- NETWORK ID : 192.168.1.128/27 
 
- BROADCAST ID : 192.168.1.159       

_______________________________________________________________________________                             
Accounting Department : 10 + 2 " network id + broadcast id " = 12 ------> 16 

- INCREMENT VALUE:
  | 128      |  64      |  32      |  16      |   8      |  4       |  2       |  1       |
  |----------|----------|----------|----------|----------|----------|----------|----------|   
  |          |    0     |     0    |    1     |     0    |     0    |     0    |       0  |

- SUBNETMASK:
  32 - 4 = 28 
  Therefore, the subnet mask for this network is : /28 
 
- NETWORK ID : 192.168.1.160/28 
 
- BROADCAST ID : 192.168.1.175

        
## ✅ Final Tabel ##

| Department | Hosts Needed | Subnet           | Range       | Subnet Mask     | Broadcast ID  |
| ---------- | ------------ | ---------------- | ----------- | --------------- | ------------- |
| IT         | 50           | 192.168.1.0/26   | .1 – .62    | 255.255.255.192 | 192.168.1.63  |
| HR         | 34           | 192.168.1.64/26  | .65 – .126  | 255.255.255.192 | 192.168.1.127 |
| Sales      | 25           | 192.168.1.128/27 | .129 – .158 | 255.255.255.224 | 192.168.1.159 |
| Accounting | 10           | 192.168.1.160/28 | .161 – .174 | 255.255.255.240 | 192.168.1.175 |
