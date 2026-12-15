# DITTO Lottery Contract

`lottery.sol` is a single Solidity contract, `DITTO`, that runs a token-priced lottery: players buy tickets with an ERC-20 token, the operator draws a winner, and the winner withdraws the prize in the same accounting units.

License: GPL-3.0. Solidity `>=0.7.0 <0.9.0`. It imports OpenZeppelin's `IERC20`.

## How it works

- The constructor takes the address of the ERC-20 token used to buy tickets, and the deployer becomes the operator.
- Defaults: `ticketPrice` 2000 tokens, `ticketCommission` 20 tokens per ticket, `maxTickets` 1000, `duration` 10080 minutes (7 days).
- `BuyTickets(n)` checks the token allowance, checks the tickets left, adds the caller to `tickets` n times and pulls `ticketPrice * n` tokens from them.
- `DrawWinnerTicket()` (operator only) picks an index from `blockhash` and `block.timestamp`, credits the winner with `tickets.length * (ticketPrice - ticketCommission)`, adds the commission to `operatorTotalCommission`, empties the ticket list and restarts the round.
- `WithdrawWinnings(tokenAddress)` pays the caller's winnings, and `WithdrawCommission(tokenAddress)` pays the operator's commission. Passing the zero address pays in native ETH, any other address pays that ERC-20.
- `RefundAll()` becomes available once `expiration` passes and refunds `ticketPrice` per ticket in native ETH.
- View helpers: `getTickets`, `getWinningsForAddress`, `checkWinningsAmount`, `IsWinner`, `CurrentWinningReward`, `RemainingTickets`.
- Operator setters: `setDuration`, `setLotteryOperator`, `setTicketPrice`, `setTicketCommission`, `setMaxTickets`.

## Reading it before you use it

These are properties of the code as written, not a review:

- The draw mixes `blockhash` and `block.timestamp`, both visible to the operator and to miners, so the winner is not unpredictable to someone who can choose when to call `DrawWinnerTicket`.
- Tickets are paid for in ERC-20, but `RefundAll` and the zero-address branch of `WithdrawWinnings` and `WithdrawCommission` send native ETH. The contract therefore needs an ETH balance for those paths to succeed; nothing in the contract funds it.
- `RefundAll` sends ETH to every holder in a loop, so a large round can run out of gas.
- There are no tests and no deployment script in this repository.

## Compiling

The repository contains only the contract. To compile it, use Foundry or Hardhat with OpenZeppelin contracts installed, for example with Foundry:

```bash
forge init --no-git .
forge install OpenZeppelin/openzeppelin-contracts
forge build
```

Then deploy with the token address as the constructor argument.
