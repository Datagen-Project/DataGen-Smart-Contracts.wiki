# DataGen.sol

## Description:

DataGen utility erc-20 token(#DG) the utility token for the Datagen infrastructure.

<table>
 <tbody>
  <tr>
   <td>totalSupply</td>
   <td>30000000</td>
  </tr>
  <tr>
   <td>decimal</td>
   <td>18</td>
  </tr>
  <tr>
   <td>name</td>
   <td>DataGen</td>
  </tr>
  <tr>
   <td>symbol</td>
   <td>#DG</td>
  </tr>
 </tbody>
</table>

# VCPrivateSale.sol 

## Description:

This smart contract is used for private sale for VCs.
They can buy #DG tokens with invest() functions.
#DG tokenPrice: 0.7; 0.9; 1.1 USDC (it depends when they bought).
Before lockTime the token owner sends 1/10 VCs #DG token to VCs wallets. 
After lockTime the token owner sends 1/10 of the remaining #DG (the total #DG amount sub the 10%) amount per 30 days.
The USDC can be claimed by the token owner during the sale.

## Function:

<table>
 <tbody>
  <tr>
   <td>Function</td>
   <td>constructor ( 
     IERC20 _token, 
     uint256 _startTime, 
     uint256 _endTime, 
     uint256 _lockTime, 
     address _USDC_ADDRESS )
</td>
  </tr>
  <tr>
   <td>Description</td>
   <td>Constructor of VCPrivateSale smart contract.</td>
  </tr>
  <tr>
   <td>Parameter</td>
   <td>IERC20 _token: DataGen Token Address

Uint256 _startTime: startTime for VCPrivateSale

Uint256 _endTime: endTime for VCPrivateSale

Uint256 _lockTime: set LockTime – during LockTime, Only the token Owner can call the function to send 1/10 of investors #DG token to VCs wallets.

Address _USDC_ADDRESS: sets USDC token address
</td>
  </tr>
  <tr>
   <td>symbol</td>
   <td>#DG</td>
  </tr>
 </tbody>
</table>