# What is rFOX

rFOX is a novel staking mechanism ratified by FOX token holders in [SCP-166](https://snapshot.org/#/shapeshiftdao.eth/proposal/0x0bb84bdf838fb90da922ce62293336bf7c0c67a9a1d6fe451ffaa29284722f9f). [SCP-186](https://snapshot.box/#/s:shapeshiftdao.eth/proposal/0x689c1b2b4552ba1103b7d9040d5e3278f05354d5223543577775a178e5c260aa) expanded it's scope including WETH<>FOX LP tokens on Arbitrum. The contracts expect that any token will be fully ERC20 compliant and not a rebasing or fee on transfer type token, just single sided FOX staking and UNIv2 LP tokens are currently expected. Stakers in contract lock their stakingToken and designate a Thorchain Rune address to associate with their staked balance. 

Stakers then receive a percentage of the Shapeshift DAO's total revenue that is accumulated through affiliate fees during each epoch. The distribution of these rewards is handled off chain by the DAO multisig, distributed as USDC to the stakers wallet, and is not part of the rFOX contract. The rFOX contract is responsible for tracking the staked balances and an arbitrary unit of rewards that are due to each staker. These reward units (similar to points) allow for an easy way to calculate each participants starting balance and ending balance for each epoch. The delta between these two values represents the accumulated rewards for a user in a given epoch, and a multiplier can be applied to then translate that into a RUNE amount for off chain distribution.

When a user chooses to unstake, they immediately stop earning rewards and enter into a cool-down period. Initially this is set at 28 days, but the contracts are intended allow for this to change. Users can choose to unstake any amount of their fully staked balance and the contract also supports multiple concurrent unstakes (potentially with differing cool down periods). After the cool down period has ended, the user is able to claim back their stakingToken.

The owner of these contracts is the Shapeshift DAO multisig and the contracts are intended to be upgradeable as determined by the DAO. Similarly, the owner has the ability to pause various features in the contract as a safeguard in the case something goes wrong.

## FAQs

### When does each epoch start and end?

Epochs align with calendar months starting on July 1st 2024. Each epoch will last for the entire calendar month ending at midnight UTC on the last day of the month. 

### When are rewards distributed and how do I receive my RUNE rewards?

Distributions of rewards will occur on the 15th of each month for the preceding month. If the 15th falls on a weekend or holiday, the distribution will be completed the following business day. Users will not need to do anything to claim their rewards and then will be sent directly to the RUNE address designated by the user in the smart contract.

### How do I change the RUNE address that I receive my rewards at? 

You can set this in the Shapeshift UI or by interacting directly with the smart contract.  Please note that whatever RUNE address is associated with the staked FOX on the last block of the epoch will determine where rewards are sent for that epoch. Any updates to the RUNE address will only apply for future epochs. 

### How do I verify that the address for RUNE is correct?

There is no ability to verify that the RUNE address supplied by the user is correct on the EVM blockchain, we have added a basic length check and additional verification will be added into the UI to ensure that the user has entered a valid address. Users do have the ability to update this address as they please, however we plan to snapshot the rune address that is set at the end of each epoch for reward distribution purposes.


### How do I get my FOX back? 

Users can unstake any amount of FOX they choose at any time.  Each amount unstaked will take 28 days to then become re-claimable by the user. 

### Can FOX staked in rFOX still be used to vote?

Yes, the DAO intends to enable a snapshot strategy for the smart contract to enable voting power for users who stake their FOX

### Can mainnet FOX be staked?

No, FOX needs to be bridged to Arbitrum prior to staking. This can be done in the Shapeshift UI. Please note that bridging FOX back to mainnet from Arbitrum through the native bridge takes 7 days.

### How will rewards and accounting be verified?

At the end of each epoch, we will post a public record of the accounting to IPFS and link it on the forum for the community to validate before rewards are sent out.  Users can verify these amounts by running the open source CLI tool included in this repo.  Once the DAO distributes the RUNE the transaction hashes for all of these distributions will be made public on IPFS as well.  Additionally, we will encode transaction metadata into the RUNE memo's to assist in auditability. 
