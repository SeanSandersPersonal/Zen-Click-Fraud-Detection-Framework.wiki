#Alerternative Smart Contract Approach

Another approach to the currently implemented smart contract is to store the IPAddresses of the potential command-and-control servers.
The struct to accomplish this task would look similar to the code below.

```solidity

struct Application{ 
  address AppAddrUsed; 
  string AppName; 
  uint AdClicks; 
  uint NonUserAdClicks; 
  string[] IPAddresses;
}

```
The variables above are as follows:
-	AppAddrUsed: Defines the blockchain address of the blockchain user that published the information to the blockchain.
-	AppName: The Android application name
-	AdClicks: The number of times an Ad was clicked by the user
-	NonUserAdClicks: The number of times an Ad was clicked without any user interaction
-	IPAddresses: An array of command-and-control server IP addresses. Assuming each application could contain multiple command-and-control servers.

If we opted to accomplish the condition of tracking valid advertisement clicks, invalid advertisement clicks, and the command-and-control server IP addresses, there would be much greater time spent in the implementation and planning phase.
