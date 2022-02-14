# DataGen.sol

### Description:

DataGen utility erc-20 token(#DG) the utility token for the Datagen infrastructure.

<table>
 <tbody>
  <tr>
   <td><b>totalSupply</b></td>
   <td>30000000</td>
  </tr>
  <tr>
   <td><b>decimal</b></td>
   <td>18</td>
  </tr>
  <tr>
   <td><b>name</b></td>
   <td>DataGen</td>
  </tr>
  <tr>
   <td><b>symbol</b></td>
   <td>#DG</td>
  </tr>
 </tbody>
</table>

# VCPrivateSale.sol 

### Description:

This smart contract is used for private sale for VCs.
They can buy #DG tokens with invest() functions.
#DG tokenPrice: 0.7; 0.9; 1.1 USDC (it depends when they bought).
Before lockTime the token owner sends 1/10 VCs #DG token to VCs wallets. 
After lockTime the token owner sends 1/10 of the remaining #DG (the total #DG amount sub the 10%) amount per 30 days.
The USDC can be claimed by the token owner during the sale.

### Functions:

#### constructor:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>constructor ( <br>
     &nbsp; IERC20 _token, <br> 
     &nbsp; uint256 _startTime, <br> 
     &nbsp; uint256 _endTime, <br>
     &nbsp; uint256 _lockTime, <br>
     &nbsp; address _USDC_ADDRESS )
</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>Constructor of VCPrivateSale smart contract.</td>
  </tr>
  <tr>
   <td><b>Parameter</b></td>
   <td>
<b>IERC20 _token</b>: DataGen Token Address. <br><br>
<b>Uint256 _startTime</b>: startTime for VCPrivateSale. <br><br>
<b>Uint256 _endTime</b>: endTime for VCPrivateSale. <br><br>
<b>Uint256 _lockTime</b>: set LockTime – during LockTime, Only the token Owner can call the function to send 1/10 of investors #DG token to VCs wallets. <br><br>
<b>Address _USDC_ADDRESS</b>: sets USDC token address. 
   </td>
  </tr>
 </tbody>
</table>

#### checkFunds:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>checkFunds( address addr ) public view returns(uint256)</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function gets the USDC balance of the addr user.</td>
  </tr>
  <tr>
   <td><b>Parameter</b></td>
   <td> <b>address addr</b>: address of the user to get USDC balance.
   </td>
  </tr>
  <tr>
   <td><b>Return</b></td>
   <td>This function returns the balance of USDC of addr wallet in uint256.</td>
  </tr>
 </tbody>
</table>

#### checkDataGenFunds:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>checkDataGenFunds( address addr ) public view returns(uint256)</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function gets the #DG token balance of the addr user.</td>
  </tr>
  <tr>
   <td><b>Parameter</b></td>
   <td> <b>address addr</b>: address of the user to get #DG token balance
   </td>
  </tr>
  <tr>
   <td><b>Return</b></td>
   <td>This function returns the balance of #DG token of addr wallet in uint256.</td>
  </tr>
 </tbody>
</table>

#### setLockTime:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>setLockTime(uint256 _lockTime) public</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function sets lockTime.</td>
  </tr>
 </tbody>
</table>

#### invest:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>invest( uint256 amountDG) external</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function makes an investment. <br><br>
Investors can call this function after startTime and before endTime of VCPrivateSale amountDG should be bigger than 20000 #DG and less than 2350000 #DG. <br><br>

tokenPrice:<br> 
     &nbsp; if amountDG <= 300000 #DG    → 1#DG = 0.7 USD <br>
     &nbsp; if amountDG <= 1300000 #DG  → 1#DG = 0.9 USDC <br>
     &nbsp; if amountDG > 1300000 #DG     → 1#DG = 1.1 USDC <br><br>
		     
warning: Before calling this function the user must approve to use USDC first.
</td>
  </tr>
  <tr>
   <td><b>Parameter</b></td>
   <td><b>uint256 amountDG</b>: #DG token amount for investment.
   </td>
  </tr>
 </tbody>
</table>

#### claimDataGen:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>claimDataGen( ) public afterClosed nonReentrant onlyOwner</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function distributes #DG tokens that they bought during VCPrivateSale. <br>
This function can only be called after VCPrivateSale finishes and only the owner can call. <br>
Before lockTime, only the token owner can call the function to send 1/10 VCs #DG token to VCs wallets. <br>
After lockTime, only the token owner can call the function to send only 1/10 of the remaining (the total amount sub the 10%) amount per 30 days.
</td>
 </tbody>
</table>

#### withdrawUSDC:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>withdrawUSDC( ) public onlyOwner</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function withdraws USDC from the smart contract to the owner's wallet. <br>
This function can only be called by the owner.
</td>
  </tr>
 </tbody>
</table>

#### withdrawDataGen:
<table>
 <tbody>
  <tr>
   <td><b>Function</b></td>
   <td>withdrawDataGen( ) public onlyOwner  afterClosed</td>
  </tr>
  <tr>
   <td><b>Description</b></td>
   <td>This function withdraws the correct amount of #DG token from smart contract to owner wallet leaving the #DG for the claim. <br>
This function can only be called by the owner, after the private sale is finished.
</td>
 </tbody>
</table>
