# DataGen.sol
### Description:
DataGen utility erc-20 token(#DG) the utility token for the Datagen infrastructure.

<table>
    <tbody>
        <tr>
            <td>
                <b>totalSupply</b>
            </td>
            <td>
                30000000
            </td>
        </tr>
        <tr>
            <td>
                <b>decimal</b>
            </td>
            <td>
                18
            </td>
        </tr>
        <tr>
            <td>
                <b>name</b>
            </td>
            <td>
                DataGen
            </td>
        </tr>
        <tr>
            <td>
                <b>symbol</b>
            </td>
            <td>
                #DG
            </td>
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
            <td>
                <b>Function</b>
            </td>
            <td>constructor ( <br>
                &nbsp; IERC20 _token, <br> 
                &nbsp; uint256 _startTime, <br> 
                &nbsp; uint256 _endTime, <br>
                &nbsp; uint256 _lockTime, <br>
                &nbsp; address _USDC_ADDRESS )
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of VCPrivateSale smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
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
            <td>
                <b>Function</b>
            </td>
            <td>
                checkFunds( address addr ) public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function gets the USDC balance of the addr user.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address addr</b>: address of the user to get USDC balance.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                This function returns the balance of USDC of addr wallet in uint256.
            </td>
        </tr>
    </tbody>
</table>

#### checkDataGenFunds:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkDataGenFunds( address addr ) public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function gets the #DG token balance of the addr user.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td><b>
                address addr</b>: address of the user to get #DG token balance
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                This function returns the balance of #DG token of addr wallet in uint256.
            </td>
        </tr>
    </tbody>
</table>

#### setLockTime:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setLockTime(uint256 _lockTime) public
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function sets lockTime.
            </td>
        </tr>
    </tbody>
</table>

#### invest:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                invest( uint256 amountDG) external
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function makes an investment. <br><br>
                Investors can call this function after startTime and before endTime of VCPrivateSale amountDG should be bigger than 20000 #DG and less than 2350000 #DG. <br><br>
                tokenPrice: <br> 
                    &nbsp; if amountDG <= 300000 #DG → 1#DG = 0.7 USD <br>
                    &nbsp; if amountDG <= 1300000 #DG → 1#DG = 0.9 USDC <br>
                    &nbsp; if amountDG > 1300000 #DG → 1#DG = 1.1 USDC <br><br>
                warning: Before calling this function the user must approve to use USDC first.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>uint256 amountDG</b>: #DG token amount for investment.
            </td>    
        </tr>
    </tbody>
</table>

#### claimDataGen:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                claimDataGen( ) public afterClosed nonReentrant onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function distributes #DG tokens that they bought during VCPrivateSale. <br>
                This function can only be called after VCPrivateSale finishes and only the owner can call. <br>
                Before lockTime, only the token owner can call the function to send 1/10 VCs #DG token to VCs wallets. <br>
                After lockTime, only the token owner can call the function to send only 1/10 of the remaining (the total amount sub the 10%) amount per 30 days.
            </td>
        </tr>    
    </tbody>
</table>

#### withdrawUSDC:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                withdrawUSDC( ) public onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function withdraws USDC from the smart contract to the owner's wallet. <br>
                This function can only be called by the owner.
            </td>
        </tr>
    </tbody>
</table>

#### withdrawDataGen:
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                withdrawDataGen( ) public onlyOwner  afterClosed
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function withdraws the correct amount of #DG token from smart contract to owner wallet leaving the #DG for the claim. <br>
                This function can only be called by the owner, after the private sale is finished.
            </td>
        </tr>    
    </tbody>
</table>

# RetailPrivateSale.sol
### Description:
This smart contract is used for private sale for retailers.
This smart contract has 150,000 #DG tokens locked until the end of the presale.
After the end of the presale, the owner distributes the #DG tokens to the investors.
The USDC can be claimed by the token owner during the sale.

### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>constructor ( <br> 
                &nbsp; IERC20 _dataGen, <br>
                &nbsp; uint256 _startTime, <br>
                &nbsp; uint256 _endTime, <br>
                &nbsp; address _USDC_ADDRESS )
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of RetailPrivateSale smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>IERC20 _dataGen</b>: DataGen Token Address. <br>
                <b>uint256 _startTime</b>: retail start time. <br>
                <b>uint256 _endTime</b>: retail end time. <br>
                <b>address _USDC_ADDRESS</b>: USDC token address.
            </td>
        </tr>
    </tbody>
</table>

#### checkFunds
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkFunds( address addr ) external view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Gets addr wallet USDC balance.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address addr</b>: wallet address for get USDC balance in this smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                returns USDC balance in this smart contract of addr wallet.
            </td>
        </tr>
    </tbody>
</table>

#### checkDataGenFunds
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkDataGenFunds( address addr ) external view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Gets addr wallet #DG token balance.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                address addr: wallet address for get #DG token balance in this smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                returns #DG token balance in this smart contract of addr wallet
            </td>
        </tr>
    </tbody>
</table>

#### invest
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                invest( uint256 amountDG ) external
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function makes an investment. <br><br>
                Only callable if the private sale started and hasn't been closed already and the maxGoal wasn't reached yet. <br>
                The current token price is looked up and the corresponding number of tokens is transferred to the receiver. <br>
                The sent value is directly forwarded to a safe multisig wallet. <br>
                This method allows users to purchase tokens on behalf of another address. <br><br>
                Before 15000 #DG → 1#DG = 0.7 USDC <br>
                After 15000 #DG    → 1#DG = 1 USDC <br>
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>uint256 amountDG</b>: amount of #DG token to invest.
            </td>
        </tr>
    </tbody>
</table>

#### claimDataGen
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                claimDataGen() external nonReentrant afterClosed
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function claims #DG token that they invest. <br>
                After retail is finished only the Token Owner can send to retailers the tokens.
            </td>
        </tr>
    </tbody>
</table>

#### withdrawUSDC
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                withdrawUSDC() external onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function withdraws USDC in this smart contract. <br>
                Only Owner can withdraw USDC.
            </td>
        </tr>
    </tbody>
</table>

#### withdrawDataGen
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                withdrawDataGen () external nonReentrant afterClosed
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function withdraws the correct amount of #DG token from smart contract to owner wallet leaving the #DG for the claim. <br>
                This function can only be called by the Owner, after the private sale is finished.
            </td>
        </tr>
    </tbody>
</table>

# TeamBonusPool.sol
### Description:
This smart contract is used to give bonuses to team members.
This smart contract has 300,000.00 #DG tokens.
Tokens will be locked until the 1st of August 2022.
Then the tokens are released in 10 equal release events( in each of them, 10% of the liquidity is made available for withdrawal; one every 30 days.

### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                constructor( IERC20 _dataGen)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of TeamBonusPool smart contract
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                IERC20 _dataGen: DataGen Token Address
            </td>
        </tr>
    </tbody>
</table>

#### sendBonus
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                sendBonus( address _receiver, uint256 _amount ) external onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function gives _amount of #DG token to _receiver as a bonus. <br>
                This function can be called by only Owner.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address_ receiver</b>: address of a team member who receives the bonus. <br><br>
                <b>uint256 _amount</b>: amount of #DG token for bonus.
            </td>
        </tr>
    </tbody>
</table>

#### releaseBonus
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                releaseBonus( ) external noonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function gets #DG tokens as a bonus. <br>
                Before the 1st of August 2022, we can not call this function. <br>
                From the 1st of August 2022, they can only withdraw 10% of their bonus. <br>
                (They can only claim 10% of their salary every 30 days).
            </td>
        </tr>
    </tbody>
</table>

#### checkBonus
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkBonus(address _checker ) public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function returns the left Bonus amount of _checker.
            </td>
        </tr>
    </tbody>
</table>

#### checkBalance
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkBalance( ) public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function returns the left Amount of #DG tokens in this smart contract.
            </td>
        </tr>
    </tbody>
</table>

#### setLockTime
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setLockTime( ) external onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function sets lockTime for releaseBonus to current time. <br>
                This function can only be called by the owner.
            </td>
        </tr>
    </tbody>
</table>

# Airdrop.sol
### Description:
This smart contract is used to give #DG tokens for the airdrop.
Users input their code on the website.
And If the code is right and we save an amount of #DG token for this code to the back-end with wallet address.
Once the airdrop is ready, the owner will release the airdrop to users.

### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                constructor( IERC20 _dataGen)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of Airdrop smart contract
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                IERC20 _dataGen: DataGen Token Address
            </td>
        </tr>
    </tbody>
</table>

#### setReferralCode
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setReferralCode ( string[] memory codes, uint256 value) onlyOwner external
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Sets airdrop referral codes
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>string[] memory codes</b>: referral codes <br><br>
                <b>uint256 value</b>: #DG value
            </td>
        </tr>
    </tbody>
</table>

#### getAirdrop
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                getAirdrop ( string memory code ) external
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function checks the code and sends the value of #DG tokens to the user's wallet. <br>
                Users can’t input more than 2 codes.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>string memory code</b>: referral code
            </td>
        </tr>
    </tbody>
</table>

#### tokensAvailable
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                tokensAvailable () public view returns (uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function returns remained #DG token count in this smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                amount of remained #DG token
            </td>
        </tr>
    </tbody>
</table>

#### withdraw
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                withdraw () external onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function sends remained #DG tokens in this smart contract to the owner’s wallet.
            </td>
        </tr>
    </tbody>
</table>

# CoFounderPool.sol
### Description:
This smart contract is used to give #DG tokens to CoFounders(Angela and Luca).
This smart contract has 3,000,000.00 #DG token( 1,500,000.00 #DG for Angela and 1,500,000.00 #DG for Luca).

150,000.00 #DG (300,000.00 #DG in total) unlocked and available from the beginning.
The other 1,350,000.00 #DG (2,700,000.00 #DG in total) will be totally locked in the smart-contract for 3 years (1,095 days).
Then the smart contract will automatically unlock 270 #DG daily for each (520 #DG daily in total).
So that they will be totally unlocked in 5,000 days.


### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                constructor( IERC20 _dataGen, address _aWallet, address _lWallet, uint256 _deployedTime)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of CoFounderPool smart contract
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>IERC20 _dataGen</b>: DataGen Token Address <br><br>
                <b>address _aWallet</b>: Angela’s wallet address <br><br>
                <b>address _lWallet</b>: Luca’s wallet address <br><br>
                <b>uint256 _deployedTime</b>: smart contract deployed Time, after 1095 days from deployed time, they can get their #DG token each day.
            </td>
        </tr>
    </tbody>
</table>

#### releaseDataGen
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                releaseDataGen () external nonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function releases #DG token to CoFounder. <br>
                At the beginning they can withdraw 150,000 #DG and after 1095 days, then they can withdraw 270 #DG daily.
            </td>
        </tr>
    </tbody>
</table>

#### setaWallet
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setaWallet (address _aWallet) external onlyAngela(msg.sender)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function sets angela’s wallet address (only Angela can change her address).
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address _aWallet</b>: new Angela’s wallet address.
            </td>
        </tr>
    </tbody>
</table>

#### setlWallet
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setlWallet (address _aWallet) external onlyLuca(msg.sender)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function sets Luca’s wallet address( onlyLuca can change his address).
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address _lWallet</b>: new Luca’s wallet address.
            </td>
        </tr>
    </tbody>
</table>

#### checkFunds
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkFunds () public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function gets remained #DG token in this smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                returns remained #DG token count
            </td>
        </tr>
    </tbody>
</table>

# MiningReservation.sol
### Description:
This smart contract has 15.000.000,00 #DG tokens.
100% locked until 1st april 2024.
After that, they are gradually released.
The minimum rate is 71.25 #DG.

The contract implements a voting mechanism.
A user who is staking more than 100,000.00 #DG in the contract can select a new address for the distribution and start a vote (in a period greater than 3 days and shorter than 60 days from the initial stake).

All users who stake more than 20 #DG can vote.
The voting duration is 30 days long.

This smart contract is used to manage the transition from Polygon blockchain to the Datagen native blockchain sending the #DG to a MiningManager smart-contract / bridge, in order to pay the miners for the computational power they are supplying to the Datagen Network.

A table of the distribution of #DG for mining through time.

<table>
    <tbody>
        <tr>
            <td>
            </td>
            <td>
                <b>4560,00 #DG x day</b>
            </td>
            <td>
                <b>H2: 2280,00 #DG x day</b>
            </td>
            <td>
                <b>H3: 1.140,00 #DG x day</b>
            </td>
            <td>
                <b>H4: 570,00 #DG x day</b>
            </td>
            <td>
                <b>H5: 285,00 #DG x day</b>
            </td>
            <td>
                <b>H6: 142,50 #DG x day</b>
            </td>
            <td>
                <b>H7: 71,25 #DG x day</b>
            </td>
        </tr>
        <tr>
            <td>
                <b>H1 (days 0-1095)</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H2 (days 1095-2190)</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H3 (days 2190-3285)</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                1.248.300
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H4 (days 3285-4350)</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                1.248.300
            </td>
            <td>
                624.150
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H5: 285,00 #DG x day</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                1.248.300
            </td>
            <td>
                624.150
            </td>
            <td>
                312.075
            </td>
            <td>
                0
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H6: 142,50 #DG x day</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                1.248.300
            </td>
            <td>
                624.150
            </td>
            <td>
                312.075
            </td>
            <td>
                156.037,50
            </td>
            <td>
                0
            </td>
        </tr>
        <tr>
            <td>
                <b>H7: 71,25 #DG x day</b>
            </td>
            <td>
                4.993.200
            </td>
            <td>
                2.496.600
            </td>
            <td>
                1.248.300
            </td>
            <td>
                624.150
            </td>
            <td>
                312.075
            </td>
            <td>
                156.037,50
            </td>
            <td>
                78.018,75
            </td>
        </tr>
    </tbody>
</table>

### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                constructor( IERC20 _dataGen)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of MiningReservation smart contract
            </td>
        </tr>
    </tbody>
</table>

#### setMiningLogicManagerAddress
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setMiningLogicManagerAddress ( <br>
                &nbsp; address[] memory _newMiningLogicManagerAddress, <br>
                &nbsp; uint[] memory _percent ) internal afterVotation )
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Sets new mining logic manager addresses and percents.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                address[] memory _newMiningLogicManagerAddress: new mining logic manager addresses <br><br>
                uint[] memory _percent: percent of each address
            </td>
        </tr>
    </tbody>
</table>

#### stake
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                stake( uint256 amount) external nonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Users stake their amount of #DG token to vote. <br>
                After voting, they can get back their staked DG token. <br><br>
                Stakers who stake more than 100,000.00 #DG has to set new MiningLogicAddresses and voting start time. <br>
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>uint256 amount</b>: the amount of #DG token to stake
            </td>
        </tr>
    </tbody>
</table>

#### voteOptionSet
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                voteOptionSet( <br>
                &nbsp; address[] memory _newMiningLogicManagerAddress, <br>
                &nbsp; uint[] memory _percent, <br>
                &nbsp; uint _voteStartTime) external onlyVoteSetter duringVoteSetTime
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Used to set MiningLogicAddresses and voting start time.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address[] memory _newMiningLogicManagerAddress</b>: new mining logic manager addresses <br>
                <b>uint[] memory _percent</b>: percent of each address <br>
                <b>uint _voteStartTime</b>: votation start time.
            </td>
        </tr>
    </tbody>
</table>

#### vote
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                vote( uint256 position) external duringVotation nonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Users who stake more than 20 #DG tokens can vote. <br>
                They can vote in 2 options: <br>
                1 - deadAddress <br>
                2 - new mining logic manager addresses (wallets or smart contracts, including bridges)
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>uint256 position</b> the position where to vote.
            </td>
        </tr>
    </tbody>
</table>

#### getVoteInfo
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                getVoteInfo( uint256 position) external view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Returns how many users vote in this position.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>uint256 position</b>: position for get vote info
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                vote in this position
            </td>
        </tr>
    </tbody>
</table>

#### getWinner
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                getWinner() external afterVotation returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Calculate the winner. <br>
                This function must be called after voting only by a staker. <br>
                After calculating the winner, this function sets a new mining wallet address-based winner. <br>
                And also return staked #DG token to stakers. <br>
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                Returns winner( 1: deadAddress, 2: new mining logic manager addresses)
            </td>
        </tr>
    </tbody>
</table>

#### releaseDataGen
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                releaseDataGen() public nonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function releases #DG tokens to mining logic manager addresses. <br><br>
                After 1st June 2024, this function withdraw the amount of #DG token to MiningLogicManagerWallet – default wallet is deadAddress.
            </td>
        </tr>
    </tbody>
</table>

# ReservedPool.sol
### Description:
This smart contract has 1,500,000.00 #DG tokens.
It holds in storage the treasury of the company (B-Datagray Limited).
100% locked until 21st December 2023.

750,000.00 #DGs will be released between 21st December 2023 and 15th December 2024, releasing them in 12 events, one every 30 days.

Other 750,000.00 #DGs will be locked in the Reserved Pool and from 15th December 2024, releasing them in 24 events, one every 30 days.

### Functions:
#### constructor
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                constructor( IERC20 _dataGen, address _companyWallet)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Constructor of ReservedPool smart contract
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>IERC20 _dataGen</b>: DataGen Token Address. <br><br>
                <b>address _companyWallet</b>: company wallet address.
            </td>
        </tr>
    </tbody>
</table>

#### setCompanyWallet
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                setCompanyWallet( address _companyWallet) public onlyOwner
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Set a new company wallet address. onlyOwner can call this function.
            </td>
        </tr>
        <tr>
            <td>
                <b>Parameter</b>
            </td>
            <td>
                <b>address _companyWallet</b>: company wallet address.
            </td>
        </tr>
    </tbody>
</table>

#### checkFunds
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                checkFunds( ) public view returns(uint256)
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                Gets remained #DG token in this smart contract.
            </td>
        </tr>
        <tr>
            <td>
                <b>Return</b>
            </td>
            <td>
                Returns remained #DG token in this smart contract.
            </td>
        </tr>
    </tbody>
</table>

#### releaseDataGen
<table>
    <tbody>
        <tr>
            <td>
                <b>Function</b>
            </td>
            <td>
                releaseDataGen( ) public firstRelease nonReentrant
            </td>
        </tr>
        <tr>
            <td>
                <b>Description</b>
            </td>
            <td>
                This function releases #DG tokens to the company’s wallet(s). <br><br>
                Before 15th December 2024, this function withdraws an amount of #DG tokens to the company wallet(s) every 30days from 21st December 2023 – 12 events and each event can withdraw 62500 #DG tokens. <br><br>
                After 15th December 2024, this function withdraws an amount of #DG tokens to the company wallet every 30days. <br>
                24 events – each event can withdraw 31,250.00 #DG token.
            </td>
        </tr>
    </tbody>
</table>