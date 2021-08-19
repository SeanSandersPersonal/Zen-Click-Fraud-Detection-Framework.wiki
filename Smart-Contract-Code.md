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

```
code
```