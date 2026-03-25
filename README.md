# Ethernaut Solutions - Alisher (NUU)
Total Score: 12 Points

### 1. Fallback (1 pt)
Method: Contributed small amount then called fallback to become owner.
`await contract.contribute({value: toWei("0.0001")})`
`await ethereum.sendTransaction({from: player, to: instance, value: toWei("0.001")})`

### 2. Fallout (1 pt)
Method: Called the incorrectly named constructor `Fal1out()`.

### 4. Telephone (1 pt)
Method: Used a proxy contract to make `tx.origin != msg.sender`.

### 5. Token (2 pts)
Method: Integer underflow by transferring more than balance.
`await contract.transfer('0x...', 21)`

### 6. Delegation (2 pts)
Method: Sent `delegatecall` with `pwn()` function signature.

### 7. Force (3 pts)
Method: Used `selfdestruct` to force send ETH to the contract.

### 12. Privacy (2 pts)
Method: Read secret key from storage slot 5 using `getStorageAt`.

### Proof of Completion (Total 14 Points)
![NUU-Ethernaut-14Points](./Ethernaut-Solutions-NUU-14.png)
