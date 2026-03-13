# Architecture
    
This generic architecture covers the dual-program structure: Base Token Program + Transfer Hook Program.

```mermaid
graph TD
    User([User])
    Admin([Admin Authority])
    
    subgraph "Base Program (`sss-token`)"
        StablecoinState[StablecoinState PDA]
        Roles[Role PDAs]
        Minter[MinterInfo]
        Multisig[MultisigConfig & Proposals]
    end
    
    subgraph "Transfer Hook (`sss-transfer-hook`)"
        HookConfig[TransferHookConfig PDA]
        Blacklist[BlacklistEntry]
        Whitelist[WhitelistEntry]
    end
    
    subgraph "Token-2022 Contract"
        SPLMint[SPL Mint Account]
        SPLTokenAcc[SPL Token Account]
    end
    
    User -->|Transfer/Mint/Burn| SPLTokenAcc
    SPLTokenAcc -->|Transfer| SPLMint
    SPLMint <-->|Transfer Hook Callback| HookConfig
    
    Admin -->|Manage Roles| Roles
    Admin -->|Manage Global Config| StablecoinState
    Admin -->|Manage Blacklist/Whitelist| Blacklist
    Admin -->|Update Transfer Hook Config| HookConfig
```