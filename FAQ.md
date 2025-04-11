# Frequently Asked Questions (FAQ)

## General Questions

### What is IOTA MCP Server?
# Frequently Asked Questions (FAQ)

## General Questions

### What is IOTA MCP Server?

IOTA MCP Server is a comprehensive Model Context Protocol (MCP) server that provides blockchain services for IOTA and multiple EVM-compatible networks. It enables AI agents to interact with IOTA, Shimmer, and other blockchain networks through a unified interface.

### What can I do with IOTA MCP Server?

You can:

- Query blockchain state (balances, transactions, blocks)
- Interact with smart contracts
- Transfer tokens (native, ERC20, ERC721, ERC1155)
- Use IOTA-specific services (staking, network status)
- Query token metadata and balances
- Access services across 30+ EVM networks
- Use ENS name resolution for addresses

### Which networks are supported?

We support multiple networks including:

- IOTA Networks (IOTA EVM Mainnet, IOTA Testnet, Shimmer)
- Major EVM Networks (Ethereum, Optimism, Arbitrum, Base, Polygon)
- And 25+ other EVM-compatible networks

## Installation & Setup

### What are the system requirements?

- Bun 1.0.0 or higher
- Node.js 18.0.0 or higher (if not using Bun)
- Git
- A text editor (VS Code recommended)

### How do I install the server?

1. Clone the repository:
   ```bash
   git clone https://github.com/Danielmark001/iota_evm_mcp_server.git
   cd iota_evm_mcp_server
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
4. Configure your `.env` file with appropriate values

### How do I start the server?

For CLI tools:

```bash
bun start
```

For web applications:

```bash
bun start:http
```

## Configuration

### How do I configure the IOTA node connection?

Update your `.env` file with:

```bash
IOTA_JWT_TOKEN=your_jwt_token_here
IOTA_NODE_URL=https://api.iota.org
IOTA_MNEMONIC=your_mnemonic_here
```

### How do I change the default network?

Set `DEFAULT_CHAIN_ID` in your `.env` file. For IOTA EVM Mainnet, use:

```bash
DEFAULT_CHAIN_ID=1074
```

### Do I need SSL certificates?

SSL certificates are optional for development but recommended for production. Configure them in your `.env` file:

```bash
SSL_CERT_PATH=./certs/client.crt
SSL_KEY_PATH=./certs/client.key
SSL_CA_PATH=./certs/iota-root-ca.crt
```

## Development

### How do I run tests?

Run all tests:

```bash
bun test
```

Run specific tests:

```bash
bun test test/iota-defi-agent.test.ts
```

### How do I contribute to the project?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
   See CONTRIBUTING.md for detailed guidelines.

### How do I report bugs?

Open an issue on GitHub with:

- Description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Node version, etc.)

## Troubleshooting

### Why am I getting "Cannot find module 'bun:test'"?

This error occurs when TypeScript can't find type definitions for Bun. To fix:

1. Install bun-types: `bun add -d bun-types`
2. Add `"types": ["bun-types"]` to your tsconfig.json

### Why can't I connect to the IOTA network?

Check:

1. Your IOTA_NODE_URL is correct
2. Your IOTA_JWT_TOKEN is valid
3. Your network connection is stable
4. The IOTA node is operational

### Why are my transactions failing?

Common reasons:

1. Insufficient balance
2. Invalid mnemonic
3. Network congestion
4. Gas price too low (for EVM networks)

### How do I debug connection issues?

1. Check your environment variables
2. Verify network connectivity
3. Check the server logs
4. Use the built-in health check endpoint
5. Verify your JWT token hasn't expired

## AI Integration

### How do I integrate with AI models?

Use the MCP client in your AI application:

```javascript
const mcpClient = new McpClient({
  endpoint: "http://localhost:3001",
});
```

### What AI platforms are supported?

The server works with any AI platform that supports the Model Context Protocol, including:

- OpenAI's GPT models
- Anthropic's Claude
- Custom AI agents

### How do I handle rate limiting?

The server implements standard rate limiting. Monitor the response headers:

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

## Support

### Where can I get help?

- GitHub Issues
- Discord Community
- Documentation Wiki
- Stack Overflow (tag: iota-mcp-server)

### Is commercial support available?

Yes, contact us through:

- Email: support@example.com
- Discord: [Join our community](https://discord.gg/your-discord)
- GitHub Sponsors

IOTA MCP Server is a comprehensive Model Context Protocol (MCP) server that provides blockchain services for IOTA and multiple EVM-compatible networks. It enables AI agents to interact with IOTA, Shimmer, and other blockchain networks through a unified interface.

### What can I do with IOTA MCP Server?

You can:

- Query blockchain state (balances, transactions, blocks)
- Interact with smart contracts
- Transfer tokens (native, ERC20, ERC721, ERC1155)
- Use IOTA-specific services (staking, network status)
- Query token metadata and balances
- Access services across 30+ EVM networks
- Use ENS name resolution for addresses

### Which networks are supported?

We support multiple networks including:

- IOTA Networks (IOTA EVM Mainnet, IOTA Testnet, Shimmer)
- Major EVM Networks (Ethereum, Optimism, Arbitrum, Base, Polygon)
- And 25+ other EVM-compatible networks

## Installation & Setup

### What are the system requirements?

- Bun 1.0.0 or higher
- Node.js 18.0.0 or higher (if not using Bun)
- Git
- A text editor (VS Code recommended)

### How do I install the server?

1. Clone the repository:
   ```bash
   git clone https://github.com/Danielmark001/iota_evm_mcp_server.git
   cd iota_evm_mcp_server
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
4. Configure your `.env` file with appropriate values

### How do I start the server?

For CLI tools:

```bash
bun start
```

For web applications:

```bash
bun start:http
```

## Configuration

### How do I configure the IOTA node connection?

Update your `.env` file with:

```bash
IOTA_JWT_TOKEN=your_jwt_token_here
IOTA_NODE_URL=https://api.iota.org
IOTA_MNEMONIC=your_mnemonic_here
```

### How do I change the default network?

Set `DEFAULT_CHAIN_ID` in your `.env` file. For IOTA EVM Mainnet, use:

```bash
DEFAULT_CHAIN_ID=1074
```

### Do I need SSL certificates?

SSL certificates are optional for development but recommended for production. Configure them in your `.env` file:

```bash
SSL_CERT_PATH=./certs/client.crt
SSL_KEY_PATH=./certs/client.key
SSL_CA_PATH=./certs/iota-root-ca.crt
```

## Development

### How do I run tests?

Run all tests:

```bash
bun test
```

Run specific tests:

```bash
bun test test/iota-defi-agent.test.ts
```

### How do I contribute to the project?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request
   See CONTRIBUTING.md for detailed guidelines.

### How do I report bugs?

Open an issue on GitHub with:

- Description of the bug
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, Node version, etc.)

## Troubleshooting

### Why am I getting "Cannot find module 'bun:test'"?

This error occurs when TypeScript can't find type definitions for Bun. To fix:

1. Install bun-types: `bun add -d bun-types`
2. Add `"types": ["bun-types"]` to your tsconfig.json

### Why can't I connect to the IOTA network?

Check:

1. Your IOTA_NODE_URL is correct
2. Your IOTA_JWT_TOKEN is valid
3. Your network connection is stable
4. The IOTA node is operational

### Why are my transactions failing?

Common reasons:

1. Insufficient balance
2. Invalid mnemonic
3. Network congestion
4. Gas price too low (for EVM networks)

### How do I debug connection issues?

1. Check your environment variables
2. Verify network connectivity
3. Check the server logs
4. Use the built-in health check endpoint
5. Verify your JWT token hasn't expired

## AI Integration

### How do I integrate with AI models?

Use the MCP client in your AI application:

```javascript
const mcpClient = new McpClient({
  endpoint: "http://localhost:3001",
});
```

### What AI platforms are supported?

The server works with any AI platform that supports the Model Context Protocol, including:

- OpenAI's GPT models
- Anthropic's Claude
- Custom AI agents

### How do I handle rate limiting?

The server implements standard rate limiting. Monitor the response headers:

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`

## Support

### Where can I get help?

- GitHub Issues
- Discord Community
- Documentation Wiki
- Stack Overflow (tag: iota-mcp-server)

### Is commercial support available?

Yes, contact us through:

- Email: support@example.com
- Discord: [Join our community](https://discord.gg/your-discord)
- GitHub Sponsors
