[![MSeeP.ai Security Assessment Badge](https://mseep.net/pr/hive-intel-crypto-mcp-token-contract-badge.png)](https://mseep.ai/app/hive-intel-crypto-mcp-token-contract)

# Hive MCP Token & Contract Data

## Overview
Model Context Protocol (MCP) server for blockchain token and smart contract analytics. This MCP provides comprehensive tools for analyzing token metrics, contract interactions, and on-chain smart contract data across multiple blockchain networks.

## Connection Details
- **Transport**: HTTP (Remote only)
- **URL**: `https://mcp.hiveintelligence.xyz/hive_token_contract/mcp`
- **Protocol**: Model Context Protocol (MCP)

## Features
- Token metadata and statistics
- Smart contract verification and analysis
- Token holder distribution
- Contract event monitoring
- Token transfer tracking
- Supply metrics (circulating, total, max)
- Contract source code analysis
- ABI decoding and interaction
- Token economics analysis
- Contract upgrade detection
- Multi-signature wallet tracking
- Token burn and mint events

## Usage

### Claude Desktop Configuration
Add to your Claude Desktop configuration file:

```json
{
  "mcpServers": {
    "hive-token-contract": {
      "url": "https://mcp.hiveintelligence.xyz/hive_token_contract/mcp",
      "transport": "http"
    }
  }
}
```

### MCP Client Integration
```javascript
import { Client } from '@modelcontextprotocol/sdk';

const client = new Client({
  name: 'token-contract-client',
  version: '1.0.0'
});

await client.connect({
  url: 'https://mcp.hiveintelligence.xyz/hive_token_contract/mcp',
  transport: 'http'
});
```

## Available Tools

### `get_token_info`
Retrieve comprehensive token information
```json
{
  "tool": "get_token_info",
  "params": {
    "contract_address": "0x...",
    "chain": "ethereum"
  }
}
```

### `analyze_holders`
Analyze token holder distribution
```json
{
  "tool": "analyze_holders",
  "params": {
    "token_address": "0x...",
    "top_holders": 100,
    "include_exchanges": false
  }
}
```

### `monitor_contract_events`
Monitor smart contract events
```json
{
  "tool": "monitor_contract_events",
  "params": {
    "contract": "0x...",
    "event_types": ["Transfer", "Approval"],
    "from_block": "latest"
  }
}
```

### `verify_contract`
Verify and analyze contract code
```json
{
  "tool": "verify_contract",
  "params": {
    "address": "0x...",
    "chain": "ethereum",
    "check_upgradeable": true
  }
}
```

### `track_token_supply`
Track token supply metrics
```json
{
  "tool": "track_token_supply",
  "params": {
    "token": "0x...",
    "metrics": ["circulating", "total", "burned", "locked"]
  }
}
```

## Keywords
smart contract, token analytics, ERC20, ERC721, ERC1155, blockchain, contract verification, token holders, contract events, ABI, application binary interface, token supply, tokenomics, contract analysis, on-chain data, multi-chain, cross-chain, contract interaction, token transfers, burn and mint, contract upgrades, proxy contracts, MCP, Model Context Protocol, Web3, decentralized, HTTP MCP server, remote MCP, Hive Intelligence, Solidity, Vyper, smart contract security, token distribution, whale tracking

## License
MIT

## Support
For issues and feature requests, please open an issue on GitHub.

## About Hive Intelligence
Part of the Hive Intelligence suite of blockchain analytics MCP servers.