# Captive Insurance

## High level overview

```mermaid
sequenceDiagram
    participant User
    participant Contract as FoldCaptiveStaking Contract
    participant Uniswap as Uniswap V3

    Note over User,Uniswap: Process for Managing FOLD Token Liquidity

    User->>Contract: Deposit FOLD Tokens

    activate Contract
    Contract->>Uniswap: Provide Liquidity
    Uniswap-->>Contract: Swap Fees + Rewards
    deactivate Contract

    loop Automated Compounding
        Contract->>Contract: Compound Accrued Fees
    end

    User->>Contract: Request Withdrawal
    activate Contract
    Note over Contract: 14 Day Period
    Contract-->>User: Return FOLD Tokens + Rewards
    deactivate Contract
```