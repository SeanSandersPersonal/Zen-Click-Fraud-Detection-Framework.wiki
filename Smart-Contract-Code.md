# Smart Contract Code Details

The Jimple code we are interesting in looking for that is associated with click fraud is as follows:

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
The code is as follows:

```solidity
pragma solidity >=0.5.15;
pragma experimental ABIEncoderV2;



contract ApplicationAdvert{
    
    // ----------------------STRUCT FOR APPLICATION SIDE-----------------------------------------
    struct Application{
        address AppAddrUsed;
        string AppName;
        uint clicks;
    }
    
    string private AppNameSet;
    // -------------------------------MAPPINGS-----------------------------------------------
    mapping(string => Application) private app;
    
   
    function SetAppName(string memory name) public{
            AppNameSet = name;
	        app[name].AppName=name;
	        app[name].AppAddrUsed = msg.sender;
	   
	}
	
	function IncrementClickCount() public{
	
	    app[AppNameSet].clicks=app[AppNameSet].clicks+1;
	}
	
 
	
    function ReturnStructAppName() public view returns(string memory){
	   return app[AppNameSet].AppName; 
	}
	
	function ReturnClicks() public view returns(uint){
	   return app[AppNameSet].clicks; 
	}

}
```