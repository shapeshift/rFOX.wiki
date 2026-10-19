# What is rFOX

rFOX is a novel staking mechanism ratified by FOX token holders in [SCP-166](https://snapshot.org/#/shapeshiftdao.eth/proposal/0x0bb84bdf838fb90da922ce62293336bf7c0c67a9a1d6fe451ffaa29284722f9f). [SCP-186](https://snapshot.box/#/s:shapeshiftdao.eth/proposal/0x689c1b2b4552ba1103b7d9040d5e3278f05354d5223543577775a178e5c260aa) expanded its scope to include WETH<>FOX LP tokens on Arbitrum. The LP program was sunset in January of 2026, and distributions moved to USDC in February of 2026. [SCP-219](https://snapshot.org/#/s:shapeshiftdao.eth/proposal/0xea83842972df870d6130cb97220d8c90f5a595577835e5f46a09ff7aa8e04d7d) moved rFOX from Arbitrum to Ethereum mainnet on October 1st, 2026, and the Arbitrum contracts no longer earn rewards. [SCP-223](https://snapshot.org/#/s:shapeshiftdao.eth/proposal/0xf84b544fab89ef98f50bac0f6376c4368f00765ff1d420b501927ce812b6ccad) replaced the 5% FOX burn with a 5% FOX buyback held by the DAO treasury. The contracts expect that any token will be fully ERC20 compliant and not a rebasing or fee on transfer type token; only single sided FOX staking is currently expected. Stakers in contract lock their staking token.

Stakers then receive a percentage of the Shapeshift DAO's total revenue that is accumulated through affiliate fees during each epoch. The distribution of these rewards is handled off chain by the DAO multisig, distributed as USDC to the stakers wallet, and is not part of the rFOX contract. The rFOX contract is responsible for tracking the staked balances and an arbitrary unit of rewards that are due to each staker. These reward units (similar to points) allow for an easy way to calculate each participants starting balance and ending balance for each epoch. The delta between these two values represents the accumulated rewards for a user in a given epoch, and a multiplier can be applied to then translate that into a USDC amount for off chain distribution.

When a user chooses to unstake, they immediately stop earning rewards and enter into a cool-down period. Initially this is set at 28 days, but the contracts are intended to allow for this to change. Users can choose to unstake any amount of their fully staked balance and the contract also supports multiple concurrent unstakes (potentially with differing cool down periods). After the cool down period has ended, the user is able to claim back their stakingToken.

The owner of these contracts is the Shapeshift DAO multisig and the contracts are intended to be upgradeable as determined by the DAO. Similarly, the owner has the ability to pause various features in the contract as a safeguard in the case something goes wrong.

## FAQs

### When are rewards distributed and how do I receive my rewards?

Rewards for each epoch are distributed at the beginning of the following month, once the accounting has been published. Users will not need to do anything to claim their rewards and they will be sent directly to the staking address designated by the user in the smart contract.

### When does each epoch start and end?

Epochs align with calendar months starting on July 1st 2024. Each epoch will last for the entire calendar month ending at midnight UTC on the last day of the month. 

### How do I get my FOX back? 

Users can unstake any amount of FOX they choose at any time. Each amount unstaked will take 28 days to then become re-claimable by the user. 

### Can FOX staked in rFOX still be used to vote?

Yes, the DAO intends to enable a snapshot strategy for the smart contract to enable voting power for users who stake their FOX

### Can mainnet FOX be staked?

Yes. As of October 1st, 2026 ([SCP-219](https://snapshot.org/#/s:shapeshiftdao.eth/proposal/0xea83842972df870d6130cb97220d8c90f5a595577835e5f46a09ff7aa8e04d7d)), rFOX lives on Ethereum mainnet and FOX can be staked directly without bridging. See [rFOX addresses](https://github.com/shapeshift/rFOX/wiki/rFOX-addresses) for the contract.

### I staked on Arbitrum, what do I do?

The Arbitrum contracts stopped earning rewards on October 1st, 2026, and their unstaking cooldown was reduced to 0 days so stakers can move without waiting. Rewards accrued before the migration are still paid out. To keep earning, unstake and claim your FOX on Arbitrum, bridge it to mainnet, and stake it into the Ethereum contract. All of this can be done in the Shapeshift UI.

### What share of revenue goes to stakers?

Stakers receive 25% of DAO revenue in USDC. Separately, 5% of revenue is used to buy back FOX for the DAO treasury.

### How will rewards and accounting be verified?

At the end of each epoch, we will post a public record of the accounting to IPFS and link it on the forum for the community to validate before rewards are sent out.  Users can verify these amounts by running the open source CLI tool included in this repo. 
