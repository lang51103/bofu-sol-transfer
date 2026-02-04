# BOFU - Solana Sol Transfer Application

A Next.js-based web application built on the Solana blockchain that enables users to send SOL tokens to specified wallet addresses using Phantom or Backpack wallet integrations.

## Project Overview

BOFU is a fun and engaging Solana frontend application that combines storytelling with utility. The project features an interactive "About" component that allows users to connect their Solana wallets and transfer SOL tokens while enjoying narratives about the fictional "BOFU" currency in Funnycoinville.

## Tech Stack

- **Framework**: Next.js 12.1.2
- **Language**: TypeScript
- **Blockchain**: Solana Web3.js
- **Wallet Integration**: 
  - @solana/wallet-adapter-react
  - @solana/wallet-adapter-react-ui
  - Phantom Wallet Adapter
  - Backpack Wallet Adapter
- **Styling**: CSS Modules
- **Node.js**: React 18.0.0

## Project Structure

```
bofu-sol-transfer/
├── components/              # React components
│   ├── About.tsx           # Main component with story and SOL transfer functionality
│   ├── AppBar.tsx          # Navigation header with branding
│   ├── BalanceDisplay.tsx  # Wallet balance display (currently unused)
│   ├── SendSolForm.tsx     # SOL transfer form component (currently unused)
│   └── WalletContextProvider.tsx  # Solana wallet context provider
├── constants/
│   └── Constants.ts        # Application constants including story narratives
├── pages/
│   ├── _app.tsx            # Next.js app wrapper
│   └── index.tsx           # Home page
├── public/                 # Static assets
├── styles/
│   ├── globals.css         # Global styles
│   └── Home.module.css     # Home page styles
├── package.json
├── tsconfig.json
└── next.config.js
```

## Key Features

### Wallet Integration
- Multi-wallet support with Phantom and Backpack adapters
- Solana Devnet connection for testing
- Secure transaction signing through connected wallets

### Sol Transfer
The `About` component provides functionality to:
- Connect a Solana wallet (Phantom or Backpack)
- Send exactly 1 SOL to a hardcoded recipient address (`JUdkx9cRzAXyNSqUbnp7Hs3ZH6m9LyNy21wXnkodjwV`)
- Track transaction signatures on the Solana Explorer
- View transaction status on Devnet

### Interactive Storytelling
The app includes narratives about the BOFU currency stored in `Constants.ts` that provide context and personality to the application.

### App Header
The navigation bar displays the project tagline "Home.Story.Comiconomics.utility" with social media placeholders.

## Available Scripts

```bash
# Development server (runs on http://localhost:3000)
npm run dev

# Build for production
npm run build

# Start production server
npm start

# Run ESLint
npm run lint
```

## Getting Started

### Prerequisites
- Node.js 14+ and npm
- A Solana Devnet wallet with test SOL (Phantom or Backpack)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/bofu-sol-transfer.git
   cd bofu-sol-transfer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

### Using the Application

1. **Connect Wallet**: Click the wallet connection button to link your Phantom or Backpack wallet
2. **View Story**: Read about the BOFU currency and its narrative
3. **Send SOL**: Click to send 1 SOL to the BOFU recipient address
4. **Track Transaction**: View your transaction on Solana Explorer via the provided link

## Current State

- The main `Home` component currently displays only the `About` component
- `BalanceDisplay` and `SendSolForm` components are commented out in the main page
- The SOL transfer functionality is hardcoded to a single recipient address
- Connection is set to Solana Devnet for testing purposes

## Future Enhancements

- Enable dynamic recipient address input (SendSolForm component)
- Implement balance display functionality
- Add transaction history
- Enhance UI/UX design
- Deploy to mainnet
- Add additional wallet adapters

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Disclaimer

This is a development/testing application using Solana Devnet. Only use test SOL from faucets. The hardcoded recipient address is for demonstration purposes only.
