# BSC Front-Running Bot

A proof-of-concept bot designed to monitor the BSC mempool for profitable front-running opportunities on PancakeSwap. This tool identifies pending transactions with significant price impact and attempts to execute a buy/sell order within the same block for immediate profit.

## Key Features
- Real-time mempool scanning via WebSocket connection.
- Transaction decoding to identify target tokens and liquidity pools.
- Dynamic gas fee calculation to ensure priority execution.

## Tech Stack
- *Runtime:* Node.js
- *Libraries:* Ethers.js, WebSockets
