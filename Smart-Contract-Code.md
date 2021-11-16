# Smart Contract Code Details

The Jimple code we are interested in looking for that is associated with click fraud is as follows:

```
try {
    this.adView.performClick(); this.adView.setPressed(true);
} catch (InterruptedException e) {
    e.printStackTrace();
}

```
## Requirement 
This requires that we generate a smart contract that:
* Can Track the Android app name
* Can track the clicks for each Android app

## Smart Contract Code
At the time of creation, we opted to use the solidity compiler version that is greater than or equal to 0.5.15.

This is represented below:
```solidity
pragma solidity >=0.5.15;
```

In our contract, we have created a struct to be able to track the clicks for each application, the smart contract address for the application, the Android application name, external IP addresses, and the valid and invalid clicks.

```solidity
struct Application{
        address AppAddrUsed;
        string AppName;
        string[] ExternalIpAddr;
        uint clicks;
        uint invalidclicks;
}

```

A private string variable was set to allow for the tracking of the application.
Also, we had to create a mapping to be able to access the struct and filled it with the appropriate information.
Below is the code we used in our smart contract.

```solidity
string private AppNameSet;
    // -------------------------------MAPPINGS-----------------------------------------------
mapping(string => Application) private app;

```

To set the application name we used the function called SetAppName. This function populates the structure with the appropriate application name that is passed. Also, the ```msg.sender``` is associated with the wallet address of the individual who initiated the populating of the struct. Also, the private string variable AppNameSet is populated with the application name.
 
```solidity  
   
    function SetAppName(string memory name) public{
            AppNameSet = name;
	        app[name].AppName=name;
	        app[name].AppAddrUsed = msg.sender;
	   
	}
```

To increment the click count for every time the Android application advertisement is clicked, the function IncrementClickCount was created. The function only is in charge of incrementing the advertisement click count by one.
```solidity
	
	function IncrementClickCount() public{
	
	    app[AppNameSet].clicks=app[AppNameSet].clicks+1;
	}
	
 ```

To increment the invalid click count for every time the Android application advertisement is clicked without any user interaction, the function IncrementInvalidClickCount was created. The function only is in charge of incrementing the advertisement invalid click count by one.
```solidity
	
	function IncrementInvalidClickCount() public{
	
	    app[AppNameSet].invalidclicks=app[AppNameSet].invalidclicks+1;
	}
	
 ```
To add a specific IP address for the command and control server it is required to add the IP address using the method SetIpAddr. The parameter input is the app name that you want the external IP address to be added to. Below is the code for the method SetIpAddr.
```
function SetIpAddr(string memory IpAddr) public{
    app[AppNameSet].ExternalIpAddr.push(IpAddr);
}
```

Before returning the click, it is required to ensure that the application name is set properly. The function ReturnStructAppName was created for this purpose.
```solidity
    function ReturnStructAppName(string AppName) public view returns(string memory){
	   return app[AppName].AppName; 
	}
```

To return the information for the clicks for the specified application, the ReturnClicks function was created.
```solidity

	function ReturnClicks(string AppName) public view returns(uint){
	   return app[AppName].clicks; 
	}
```

To return the information for the invalid clicks for the specified application, the ReturnInvalidClicks function was created.
```solidity

	function ReturnInvalidClicks(string memory AppName) public view returns(uint){
	   return app[AppName].invalidclicks; 
	}
```

To return the information for the external IP addresses that exist in the application we provide the method ReturnExternalIPAddr. The input parameter for this method is AppName, which is the app name you are interested in.
```
function ReturnExternalIPAddr(string memory AppName) public view returns(string[] memory){
   return app[AppName].ExternalIpAddr; 
}
```

