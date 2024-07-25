
## Claims Process

```mermaid
sequenceDiagram
    participant User as LP (Liquidity Provider)
    participant Contract as FoldCaptiveStaking Contract
    participant Insurance as Insurance Claim Function

    User->>Contract: Stake FOLD Tokens
    Note over User,Contract: Tokens are staked for liquidity and rewards

    Contract->>Contract: Automate Compounding
    Note over Contract: Accrued fees are compounded

    User->>Insurance: Initiate Claim
    Note over Insurance: Due to service outage or other covered event

    Insurance->>Contract: Verify Claim
    Note over Contract: Check if claim is valid based on contract rules

    Contract->>User: Calculate Claim Amount
    Note over User: Based on staked amount and contract terms

    Contract->>User: Pay Claim from Deposits
    Note over User: WETH balance or equivalent is used

    User->>Contract: Close Claim
    Note over Contract,User: Claim is marked as resolved
```