# SmartContract DApp - Blockchain Assignment

A decentralized application (DApp) built with Truffle Suite, Solidity, and Web3.js that allows users to interact with a smart contract deployed on a local Ganache blockchain.

## 📋 Table of Contents
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Usage](#usage)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Screenshots](#screenshots)
- [Technologies Used](#technologies-used)
- [License](#license)

## ✨ Features

- **Message Management**: Store and retrieve messages on the blockchain
- **Value Counter**: Increment and track a numerical value
- **Real-time Statistics**: Track transactions, message changes, and value increments
- **Transaction History**: View recent blockchain transactions
- **MetaMask Integration**: Secure wallet connection
- **Responsive UI**: Modern, dark-themed interface with animations
- **Live Updates**: Real-time contract state updates

## 🔧 Prerequisites

Before running this project, make sure you have the following installed:

- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Truffle Suite** (v5.0 or higher)
- **Ganache** (GUI or CLI) - [Download here](https://trufflesuite.com/ganache/)
- **MetaMask** browser extension - [Install here](https://metamask.io/download/)
- **Git** (optional, for version control)

### Check your installations:
```bash
node --version
npm --version
truffle version
```

## 📦 Installation

### Step 1: Install Truffle globally
```bash
npm install -g truffle
```

### Step 2: Clone or download this repository
```bash
git clone <your-repository-url>
cd Assignment3
```

### Step 3: Install project dependencies (if any)
```bash
npm install
```

### Step 4: Install and setup Ganache
1. Download Ganache from [trufflesuite.com/ganache](https://trufflesuite.com/ganache/)
2. Install and open Ganache
3. Create a new workspace or use Quickstart
4. Ensure Ganache is running on `http://127.0.0.1:7545`

## 📁 Project Structure
```
Assignment3/
├── contracts/
│   └── SmartContract.sol          # Main smart contract
├── migrations/
│   └── 1_deploy_contract.js       # Deployment script
├── build/
│   └── contracts/                 # Compiled contract artifacts (auto-generated)
├── src/ or frontend/
│   ├── index.html                 # Main DApp interface
│   ├── script.js                  # (Optional) Separate JS file
│   └── style.css                  # (Optional) Separate CSS file
├── test/
│   └── test.js                    # (Optional) Contract tests
├── screenshots/                   # Screenshots for documentation
├── truffle-config.js              # Truffle configuration
├── test.html                      # Quick connection test file
├── README.md                      # This file
└── package.json                   # (Optional) Node dependencies
```

## ⚙️ Configuration

### truffle-config.js
```javascript
module.exports = {
  networks: {
    development: {
      host: "127.0.0.1",     // Localhost
      port: 7545,            // Ganache default port
      network_id: "*"        // Match any network id
    }
  },
  compilers: {
    solc: {
      version: "0.8.19"      // Solidity compiler version
    }
  }
};
```

### MetaMask Network Configuration

| Setting | Value |
|---------|-------|
| Network Name | Ganache Local |
| RPC URL | `http://127.0.0.1:7545` |
| Chain ID | `5777` or `1337` |
| Currency Symbol | ETH |

## 🚀 Deployment

### Step 1: Start Ganache
Open Ganache application and ensure it's running on port 7545

### Step 2: Compile the smart contract
```bash
truffle compile
```

Expected output:
```
Compiling .\contracts\SmartContract.sol
Artifacts written to C:\Users\...\build\contracts
Compiled successfully using:
   - solc: 0.8.19
```

### Step 3: Deploy to Ganache
```bash
truffle migrate --network development
```

Or for a fresh deployment:
```bash
truffle migrate --reset --network development
```

Expected output:
```
Starting migrations...
======================
> Network name:    'development'
> Network id:      5777

1_deploy_contract.js
====================

   Deploying 'SmartContract'
   -------------------------
   > transaction hash:    0x...
   > contract address:    0x41FD233da31D9422701e36a807908e357F51cFd5
   > block number:        1
   > gas used:            389135
   > gas price:           3.375 gwei
   
   > Saving artifacts
   -------------------------------------
   > Total cost:     0.001313330625 ETH

Summary
=======
> Total deployments:   1
> Final cost:          0.001313330625 ETH
```

### Step 4: Copy the contract address
**IMPORTANT**: Copy the contract address from the deployment output (e.g., `0x41FD233da31D9422701e36a807908e357F51cFd5`)

### Step 5: Update the frontend
Open your `index.html` file and find this line (around line 277):
```javascript
const contractAddress = "PASTE_YOUR_CONTRACT_ADDRESS_HERE";
```

Replace it with your deployed contract address:
```javascript
const contractAddress = "0x41FD233da31D9422701e36a807908e357F51cFd5";
```

## 🎯 Usage

### Step 1: Configure MetaMask

1. **Add Ganache Network**:
   - Open MetaMask
   - Click Networks dropdown → "Add Network" → "Add network manually"
   - Enter the configuration from the table above
   - Save and switch to this network

2. **Import Ganache Account**:
   - In Ganache, click the key icon 🔑 next to any account
   - Copy the private key
   - In MetaMask: Account icon → "Import Account"
   - Paste private key → Import

### Step 2: Launch the DApp

1. Navigate to your project folder
2. Open `index.html` (or `src/index.html`) in Chrome:
   - Right-click → Open with → Chrome
   - Or double-click the file

### Step 3: Connect MetaMask

1. MetaMask will prompt you to connect
2. Click "Connect" and approve
3. You should see:
   - ✅ Green "Connected" badge
   - Your account address
   - Network: Ganache (5777)
   - Your balance (~100 ETH)

### Step 4: Interact with the DApp

**Message Management**:
- Click "Set Message" tab
- Type a message
- Click "Set Message on Blockchain"
- Approve the MetaMask transaction
- Switch to "View Message" tab to see your stored message

**Value Counter**:
- Click "Increment (+1)" to add 1 to the counter
- Use quick action buttons (+5, +10, +25, +50)
- Click "Add Custom Amount" for any value
- Watch the counter and progress bar update

**View Statistics**:
- Total transactions
- Message changes
- Value increments
- Transaction history with gas usage

## 🧪 Testing

### Quick Test File

Use the included `test.html` for quick connection testing:

1. Open `test.html` in your browser
2. Click "Test Connection"
3. Approve MetaMask connection
4. Verify all details are correct

### Truffle Console Testing
```bash
truffle console --network development
```

Then run:
```javascript
// Get contract instance
let instance = await SmartContract.deployed()

// Check contract address
instance.address

// Get current message
await instance.getMessage()

// Get current value
await instance.getValue()

// Set a new message (replace with your Ganache account)
await instance.setMessage("Hello from console!", {from: "0xYourGanacheAccount"})

// Increment value
await instance.incrementValue({from: "0xYourGanacheAccount"})

// Exit console
.exit
```

### Running Automated Tests (if you have test files)
```bash
truffle test
```

## 🔧 Troubleshooting

### Problem: "Contract not deployed" error

**Solution**:
```bash
# Clean and redeploy
rmdir /s /q build
truffle compile
truffle migrate --reset --network development
```
Then update the contract address in your HTML file.

---

### Problem: "Invalid JSON RPC response"

**Solution**:
- Make sure Ganache is running
- Check that Ganache is on port 7545
- Verify `truffle-config.js` has correct host and port

---

### Problem: MetaMask transactions fail

**Solution**:
- Make sure you're on the Ganache network in MetaMask
- Verify you imported a Ganache account (should have ~100 ETH)
- Try resetting your MetaMask account:
  - MetaMask → Settings → Advanced → "Clear activity tab data"

---

### Problem: "Nonce too high" error

**Solution**:
- Ganache was restarted
- Reset MetaMask: Settings → Advanced → "Clear activity tab data"
- Or restart Ganache and redeploy contract

---

### Problem: Contract address mismatch

**Solution**:
1. Run `truffle migrate --reset`
2. Copy the NEW contract address from output
3. Update `contractAddress` in your HTML file
4. Refresh the browser

---

### Problem: MetaMask not detected

**Solution**:
- Install MetaMask extension from [metamask.io](https://metamask.io/download/)
- Make sure you're using a supported browser (Chrome, Firefox, Brave)
- Refresh the page after installing MetaMask

## 📸 Screenshots

### 1. Successful Compilation
![Compilation](screenshots/compile.png)

### 2. Successful Deployment
![Deployment](screenshots/migrate.png)

### 3. DApp Interface - Connected
![DApp Connected](screenshots/dapp-connected.png)

### 4. Setting Message
![Set Message](screenshots/set-message.png)

### 5. Incrementing Value
![Increment Value](screenshots/increment-value.png)

### 6. Transaction History
![Transaction History](screenshots/transaction-history.png)

### 7. MetaMask Connection
![MetaMask](screenshots/metamask-connection.png)

### 8. Ganache Blockchain
![Ganache](screenshots/ganache-running.png)

## 🛠️ Technologies Used

- **Solidity ^0.8.19** - Smart contract programming language
- **Truffle Suite v5.11.5** - Development framework
- **Ganache v7.9.1** - Personal blockchain for testing
- **Web3.js v1.10.0** - Ethereum JavaScript API
- **MetaMask** - Crypto wallet and gateway to blockchain
- **HTML5/CSS3/JavaScript** - Frontend technologies

## 📚 Smart Contract Functions

### Public Functions
```solidity
// Set a new message (costs gas)
function setMessage(string memory newMessage) public

// Get the current message (free, read-only)
function getMessage() public view returns (string memory)

// Increment the value by 1 (costs gas)
function incrementValue() public

// Get the current value (free, read-only)
function getValue() public view returns (uint256)

// Get the contract owner address (free, read-only)
function owner() public view returns (address)
```

## 🎓 Learning Resources

- [Truffle Documentation](https://trufflesuite.com/docs/truffle/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [Web3.js Documentation](https://web3js.readthedocs.io/)
- [MetaMask Documentation](https://docs.metamask.io/)
- [Ethereum Development Tutorial](https://ethereum.org/en/developers/tutorials/)

## 📝 Commands Reference

| Command | Description |
|---------|-------------|
| `truffle init` | Initialize new Truffle project |
| `truffle compile` | Compile smart contracts |
| `truffle compile --all` | Recompile all contracts |
| `truffle migrate` | Deploy contracts |
| `truffle migrate --reset` | Redeploy all contracts |
| `truffle console` | Interactive console |
| `truffle test` | Run tests |
| `truffle networks` | Show deployed networks |

## 🤝 Contributing

This is an academic assignment project. For suggestions or improvements:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 👨‍💻 Author

**Your Name**
- Student ID: [Your ID]
- Course: Blockchain Development
- Assignment: 3 - Truffle Suite Integration

## 📄 License

This project is submitted as part of academic coursework. All rights reserved.

---

## 📌 Important Notes

1. **Never share your private keys** - The Ganache private keys are for testing only
2. **Contract address changes** - Every time you redeploy, update the address in HTML
3. **Ganache reset** - If Ganache restarts, you must redeploy contracts
4. **Network selection** - Always ensure MetaMask is on Ganache network
5. **Gas costs** - Write operations cost gas, read operations are free

## ✅ Submission Checklist

- [ ] All contracts compile without errors
- [ ] Contracts deploy successfully to Ganache
- [ ] Frontend connects to deployed contract
- [ ] All functions work (set message, increment value)
- [ ] Screenshots included in `/screenshots` folder
- [ ] README.md is complete and accurate
- [ ] Code is well-commented
- [ ] Repository uploaded to GitHub
- [ ] ZIP file contains all required files

---

**Last Updated**: November 2025

For questions or issues, please contact: [your-email@example.com]