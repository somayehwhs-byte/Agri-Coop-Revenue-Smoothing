# Agri-Coop Revenue Smoothing

A cooperative-managed revenue smoothing pool system built on Stacks blockchain using Clarity smart contracts. This system helps agricultural cooperatives stabilize farmer revenues through price and yield index-based mechanisms.

## Overview

The Agri-Coop Revenue Smoothing system provides a decentralized solution for agricultural cooperatives to manage revenue volatility. By leveraging price and yield oracles, the system creates a smoothing mechanism that helps farmers maintain stable income across seasonal variations and market fluctuations.

## Architecture

The system consists of three core smart contracts:

### 1. Price Oracle (`price-oracle.clar`)
- **Purpose**: Aggregates futures price data from multiple sources
- **Key Features**:
  - Time-Weighted Average Price (TWAP) calculation
  - Multi-source price feed aggregation
  - Price data validation and filtering
  - Historical price tracking

### 2. Yield Oracle (`yield-oracle.clar`)
- **Purpose**: Integrates regional yield index data
- **Key Features**:
  - Regional yield data management
  - Yield index calculation
  - Historical yield tracking
  - Regional performance metrics

### 3. Smoothing Mechanism (`smoothing-mechanism.clar`)
- **Purpose**: Core revenue smoothing logic
- **Key Features**:
  - Farmer deposit management
  - Withdrawal processing
  - Seasonal payout policy enforcement
  - Pool balance management
  - Revenue distribution calculations

## How It Works

1. **Price & Yield Data**: Oracles continuously update price and yield indices from trusted sources
2. **Deposits**: Farmers deposit funds into the smoothing pool during high-revenue periods
3. **Smoothing Logic**: The mechanism calculates optimal payouts based on current prices, yields, and seasonal factors
4. **Withdrawals**: Farmers can withdraw smoothed revenues according to policy rules
5. **Seasonal Adjustments**: The system automatically adjusts for seasonal variations in agricultural production

## Benefits

- **Revenue Stability**: Reduces income volatility for cooperative members
- **Transparent**: All operations recorded on-chain
- **Decentralized**: No central authority controls the pool
- **Fair Distribution**: Algorithm-based payout calculations
- **Risk Mitigation**: Spreads price and yield risks across the cooperative

## Use Cases

- Grain farmer cooperatives managing harvest-time price volatility
- Regional agricultural groups smoothing seasonal income
- Multi-crop cooperatives balancing different harvest cycles
- Export-focused farms hedging against international price swings

## Technical Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Testing**: Vitest

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm (for testing)

### Installation

```bash
# Clone the repository
git clone https://github.com/somayehwhs-byte/Agri-Coop-Revenue-Smoothing.git
cd Agri-Coop-Revenue-Smoothing

# Install dependencies
npm install
```

### Testing

```bash
# Check contract syntax
clarinet check

# Run tests
npm test
```

### Deployment

```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## Contract Interactions

### Price Oracle
```clarity
;; Submit price data (oracle operator only)
(contract-call? .price-oracle submit-price u1000 u12345)

;; Get current TWAP
(contract-call? .price-oracle get-twap)
```

### Yield Oracle
```clarity
;; Submit yield data (oracle operator only)
(contract-call? .yield-oracle submit-yield "midwest" u95)

;; Get regional yield index
(contract-call? .yield-oracle get-regional-yield "midwest")
```

### Smoothing Mechanism
```clarity
;; Deposit funds
(contract-call? .smoothing-mechanism deposit u10000)

;; Request withdrawal
(contract-call? .smoothing-mechanism withdraw u5000)

;; Check balance
(contract-call? .smoothing-mechanism get-farmer-balance tx-sender)
```

## Security Considerations

- Oracle operators must be trusted entities
- Price and yield data should be verified from multiple sources
- Withdrawal limits prevent pool drainage
- Time-locks protect against rapid withdrawals
- Only authorized addresses can submit oracle data

## Governance

The cooperative can implement governance mechanisms to:
- Add or remove oracle operators
- Adjust smoothing parameters
- Modify seasonal payout policies
- Set withdrawal limits
- Update fee structures

## Future Enhancements

- Multi-token support for different commodities
- Integration with DeFi protocols for yield generation
- Advanced risk modeling with AI/ML predictions
- Cross-cooperative liquidity sharing
- Mobile app for farmer interactions

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Write/update tests
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For questions or issues:
- Open a GitHub issue
- Contact the cooperative administrators
- Join our community forum

## Acknowledgments

Built for agricultural cooperatives seeking blockchain-based financial stability solutions.
