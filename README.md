# Confidential Assessment

A blockchain-powered evaluation platform that leverages Fully Homomorphic Encryption (FHE) to enable private and secure assessments. Participants can complete evaluations where their responses are encrypted on-chain, ensuring only they can decrypt and access their personalized results.

## 🌟 Overview

Confidential Assessment is a decentralized platform showcasing how Fully Homomorphic Encryption can protect user privacy in blockchain applications. The system enables users to:

1. Participate in encrypted evaluations directly on the blockchain
2. Submit assessment responses that remain fully encrypted during storage
3. Decrypt their evaluation results independently using their private keys
4. Maintain absolute confidentiality - responses are never visible in plaintext

### Core Capabilities

- **End-to-End Encryption**: All assessment responses are encrypted using Zama's FHEVM before blockchain submission
- **Private Key Decryption**: Only assessment participants can decrypt their own results
- **Immutable Records**: Encrypted data is stored permanently on Ethereum blockchain
- **Automated Analysis**: On-chain algorithms process encrypted responses to generate trait assessments
- **Web3 Native**: Integrated wallet connection via RainbowKit and WalletConnect protocols
- **Streamlined Interface**: Elegant React-based UI with minimal dependencies

## 💡 Why Choose Confidential Assessment

### Privacy Protection

- **Client-Side Encryption**: Responses are encrypted in the browser before transmission
- **No Plaintext Storage**: No server ever sees unencrypted data - all data exists only in encrypted form on-chain
- **User Sovereignty**: Participants maintain complete ownership and control over their assessment data

### Advanced Technology

- **State-of-the-Art Cryptography**: Built on Zama's FHEVM for homomorphic encryption capabilities
- **Tamper-Proof Records**: Blockchain immutability ensures data integrity
- **Type-Safe Implementation**: Comprehensive TypeScript coverage for contracts and frontend
- **Enterprise-Grade Framework**: Hardhat-based development with extensive testing infrastructure

### Superior Experience

- **Intuitive Design**: Clear workflow with visual indicators and progress tracking
- **Efficient Transactions**: All responses submitted in one optimized transaction
- **Live Updates**: Real-time feedback during submission and decryption processes
- **Cross-Platform**: Fully responsive design for desktop and mobile environments

## 🔨 Technical Architecture

### Smart Contract Layer

- **Solidity**: ^0.8.24 - Ethereum smart contract language
- **Hardhat**: Complete Ethereum development environment
- **FHEVM by Zama**: Fully Homomorphic Encryption for EVM
  - `@fhevm/solidity`: ^0.8.0 - FHE Solidity integration
  - `@fhevm/hardhat-plugin`: Development and testing utilities
  - `@zama-fhe/oracle-solidity`: Oracle connectivity
- **Hardhat Deploy**: Automated deployment management
- **TypeChain**: TypeScript type generation for smart contracts
- **Ethers.js**: v6.15.0 - Ethereum interaction library

### Frontend Layer

- **React**: 19.1.1 - Component-based UI framework
- **Vite**: 7.1.6 - Modern build tooling and dev server
- **TypeScript**: 5.8.3 - Type-safe development
- **Wagmi**: 2.17.0 - React Ethereum hooks
- **Viem**: 2.37.6 - TypeScript Ethereum toolkit
- **RainbowKit**: 2.2.8 - Wallet connection interface
- **@zama-fhe/relayer-sdk**: ^0.2.0 - Client-side encryption/decryption SDK
- **@tanstack/react-query**: 5.89.0 - Async state management

### Development Infrastructure

- **ESLint**: Code quality enforcement
- **Prettier**: Automated code formatting
- **Solhint**: Solidity code analysis
- **Mocha & Chai**: Comprehensive testing suite
- **Hardhat Gas Reporter**: Transaction cost analysis
- **Hardhat Verify**: Automated contract verification

### Network Configuration

- **Local Development**: Hardhat Network with FHEVM simulation
- **Test Environment**: Sepolia test network
- **Production Ready**: Full configuration for mainnet deployment

### Supporting Services

- **Infura**: Ethereum node infrastructure
- **Etherscan**: Contract verification and block explorer
- **Decentralized Hosting**: Architecture supports IPFS deployment

## 🎯 Key Challenges Addressed

### 1. **Blockchain Privacy Limitations**

**The Challenge**: Traditional blockchains expose all transaction data publicly, preventing confidential assessment storage.

**Our Approach**: FHEVM encryption enables on-chain data storage while maintaining complete confidentiality. Responses are encrypted such that only the data owner can decrypt them.

### 2. **User Data Control**

**The Challenge**: Centralized assessment platforms control and monetize user data without participant consent or transparency.

**Our Approach**: Participants own their encrypted blockchain data. They control access permissions and can demonstrate assessment results without revealing underlying responses.

### 3. **Transparent Evaluation Logic**

**The Challenge**: Users must rely on centralized services to process data correctly and prevent result manipulation.

**Our Approach**: Smart contracts provide verifiable, immutable evaluation logic. The assessment algorithm is on-chain and auditable, guaranteeing consistent and unbiased processing.

### 4. **Long-Term Data Availability**

**The Challenge**: Traditional database-stored results can disappear when services shut down or data is deleted.

**Our Approach**: Blockchain storage provides permanent, decentralized persistence. Participants can access results through any compatible interface implementing the protocol.

### 5. **Encrypted Computation Foundation**

**The Challenge**: Future applications may need to analyze encrypted data (e.g., aggregate statistics) without decryption.

**Our Approach**: FHEVM's homomorphic properties enable computation on encrypted data, establishing the foundation for privacy-preserving data analytics.

### 6. **Decentralized Identity**

**The Challenge**: Traditional authentication requires centralized identity management systems.

**Our Approach**: Wallet-based authentication enables self-sovereign identity. Participants connect Ethereum wallets - no passwords or centralized accounts required.

## 📂 Repository Structure

```
ConfidentialPersona/
├── contracts/                    # Solidity smart contracts
│   ├── ConfidentialPersona.sol   # Main assessment contract with FHE
│   └── FHECounter.sol            # Reference FHE contract
├── deploy/                       # Deployment automation
│   └── deploy.ts                 # Hardhat-deploy setup
├── test/                         # Test suites
│   ├── ConfidentialPersona.ts    # Assessment contract tests
│   ├── FHECounter.ts             # Counter tests (local)
│   └── FHECounterSepolia.ts      # Counter tests (testnet)
├── tasks/                        # Custom Hardhat tasks
├── frontend/                     # React application
│   ├── src/
│   │   ├── components/           # React components
│   │   │   ├── PersonaApp.tsx    # Main application container
│   │   │   ├── Quiz.tsx          # Assessment interface
│   │   │   ├── Results.tsx       # Results display & decryption
│   │   │   └── Header.tsx        # Navigation component
│   │   ├── hooks/                # Custom React hooks
│   │   │   ├── useZamaInstance.ts    # FHE instance management
│   │   │   └── useEthersSigner.ts    # Ethers.js signer adapter
│   │   ├── config/               # Configuration files
│   │   │   └── contracts.ts      # Contract addresses & ABIs
│   │   ├── App.tsx               # Application root
│   │   └── main.tsx              # Entry point
│   ├── index.html                # HTML template
│   ├── package.json              # Frontend dependencies
│   └── vite.config.ts            # Vite configuration
├── hardhat.config.ts             # Hardhat configuration
├── package.json                  # Root dependencies
├── tsconfig.json                 # TypeScript configuration
├── .env                          # Environment variables (keep private!)
├── .gitignore                    # Git exclusion rules
└── README.md                     # This file
```

## 🚀 Quick Start

### Prerequisites

- **Node.js**: Version 20 or higher
- **npm**: Version 7.0.0 or higher
- **Web3 Wallet**: Metamask or compatible wallet
- **Testnet ETH**: Sepolia ETH for testing and deployment
- **Infura Access**: Account for Ethereum node connectivity
- **Etherscan API**: (Optional) For contract verification

### Installation Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/donald-campos542m/Confidential-assessment.git
   cd Confidential-assessment
   ```

2. **Install root dependencies**

   ```bash
   npm install
   ```

3. **Install frontend dependencies**

   ```bash
   cd frontend
   npm install
   cd ..
   ```

4. **Configure environment variables**

   Create a `.env` file in the root directory:

   ```env
   # Private key for deployment (without 0x prefix)
   PRIVATE_KEY=your_private_key_here

   # Infura API key for Sepolia
   INFURA_API_KEY=your_infura_api_key_here

   # Etherscan API key for contract verification
   ETHERSCAN_API_KEY=your_etherscan_api_key_here
   ```

   **⚠️ IMPORTANT**: Never commit your `.env` file. It's excluded via `.gitignore`.

### Compiling Contracts

Compile smart contracts:

```bash
npm run compile
```

This process:
- Compiles Solidity contracts
- Generates TypeScript types via TypeChain
- Creates contract artifacts in `artifacts/` directory

### Running Tests

#### Local Testing (FHEVM Simulation)

Execute tests on Hardhat network with FHEVM mock:

```bash
npm test
```

This runs all tests in the `test/` directory using a simulated FHE environment.

#### Testnet Testing

Run tests on Sepolia testnet (requires deployed contract):

```bash
npm run test:sepolia
```

### Deployment Instructions

#### Local Deployment

1. **Start local Hardhat node**

   ```bash
   npm run chain
   ```

   Keep this terminal running.

2. **Deploy contracts** (in a new terminal)

   ```bash
   npm run deploy:localhost
   ```

#### Sepolia Testnet Deployment

1. **Ensure Sepolia ETH balance** in the wallet matching your `PRIVATE_KEY`

2. **Deploy to Sepolia**

   ```bash
   npm run deploy:sepolia
   ```

3. **Initialize contract**

   After deployment, set up assessment questions on-chain:

   ```bash
   npx hardhat run scripts/initializeQuestions.ts --network sepolia
   ```

   This configures 5 questions with 2-4 options each.

4. **Verify contract** (optional)

   ```bash
   npm run verify:sepolia
   ```

5. **Update frontend configuration**

   Copy the deployed contract address and ABI:

   ```bash
   # Contract address appears after deployment
   # ABI location: deployments/sepolia/ConfidentialPersona.json
   ```

   Update `frontend/src/config/contracts.ts`:

   ```typescript
   export const CONTRACT_ADDRESS = '0xYourDeployedAddress';
   export const CONTRACT_ABI = [...]; // Copy from deployments/sepolia/ConfidentialPersona.json
   ```

### Frontend Development

1. **Navigate to frontend directory**

   ```bash
   cd frontend
   ```

2. **Start development server**

   ```bash
   npm run dev
   ```

3. **Open browser**

   Navigate to `http://localhost:5173`

4. **Connect wallet**

   Click "Connect Wallet" and choose your Ethereum wallet (Metamask, WalletConnect, etc.)

5. **Switch to Sepolia network**

   Ensure your wallet is connected to Sepolia testnet

### Building for Production

Create optimized frontend build:

```bash
cd frontend
npm run build
```

Build output is in `frontend/dist/` directory. Deploy to:
- Traditional hosting (Vercel, Netlify, AWS S3)
- Decentralized hosting (IPFS, Arweave)

## 📘 User Guide

### For Participants

1. **Connect Wallet**
   - Click "Connect Wallet" button
   - Choose your preferred wallet provider
   - Approve connection request
   - Ensure Sepolia network is selected

2. **Complete Assessment**
   - Review each of the 5 assessment questions
   - Select your preferred answer (2-4 options per question)
   - Questions cover: social behavior, planning style, problem-solving, organization, decision-making
   - Click "Submit" when all questions are answered

3. **Submission Process**
   - Responses are encrypted locally using FHE
   - Single transaction submits all encrypted responses to blockchain
   - Confirm transaction in your wallet
   - Wait for blockchain confirmation (~15 seconds on Sepolia)

4. **Access Results**
   - Navigate to "Results" tab
   - Click "Decrypt My Answers"
   - Sign decryption request in your wallet
   - Decryption occurs locally using your private key
   - View your assessment analysis:
     - **Social**: Introvert vs. Extrovert
     - **Planning**: Planner vs. Flexible
     - **Thinking**: Analytical vs. Empathetic vs. Balanced

### For Developers

#### Smart Contract Interface

**Set Questions (Owner Only)**
```solidity
function setQuestions(uint8[] calldata ids, uint8[] calldata optionsCounts) external onlyOwner
```

**Submit Single Answer**
```solidity
function submitAnswer(uint8 questionId, externalEuint8 choice, bytes calldata inputProof) external
```

**Submit Multiple Answers (Batch)**
```solidity
function submitAnswers(
    uint8[] calldata questionIds,
    externalEuint8[] calldata choices,
    bytes calldata inputProof
) external
```

**Get Questions**
```solidity
function getQuestions() external view returns (uint8[] memory ids, uint8[] memory optionsCounts)
```

**Get Single Answer**
```solidity
function getAnswer(address user, uint8 questionId) external view returns (euint8)
```

**Get Multiple Answers**
```solidity
function getAnswers(address user, uint8[] calldata questionIds) external view returns (euint8[] memory)
```

#### Frontend Integration Examples

**Creating Encrypted Input**
```typescript
import { useZamaInstance } from './hooks/useZamaInstance';

const { instance } = useZamaInstance();
const input = instance.createEncryptedInput(contractAddress, userAddress);
input.add8(answerValue); // Add 8-bit encrypted integer
const encryptedInput = await input.encrypt();
```

**Submitting Transaction**
```typescript
const contract = new Contract(contractAddress, abi, signer);
const tx = await contract.submitAnswers(
  questionIds,
  encryptedInput.handles,
  encryptedInput.inputProof
);
await tx.wait();
```

**Decrypting Results**
```typescript
const keypair = instance.generateKeypair();
const eip712 = instance.createEIP712(
  keypair.publicKey,
  [contractAddress],
  startTimestamp,
  validityDays
);
const signature = await signer.signTypedData(eip712.domain, eip712.types, eip712.message);
const result = await instance.userDecrypt(
  encryptedHandles,
  keypair.privateKey,
  keypair.publicKey,
  signature,
  [contractAddress],
  userAddress,
  startTimestamp,
  validityDays
);
```

## 🧪 Testing Approach

### Smart Contract Testing

**Unit Tests** (`test/ConfidentialPersona.ts`)
- Question configuration
- Single answer submission
- Batch answer submission
- Answer retrieval
- Encryption/decryption workflow
- Access control verification

**Integration Testing**
- End-to-end participant flow
- Multi-user interactions
- Edge case handling (invalid inputs, overflow, etc.)

**Coverage Objectives**
- 100% function coverage
- 95%+ branch coverage
- All error paths tested

Run coverage report:
```bash
npm run coverage
```

### Frontend Testing

Manual testing checklist:
- [ ] Wallet connection (multiple providers)
- [ ] Network switching
- [ ] Assessment submission (all questions)
- [ ] Partial submission handling
- [ ] Transaction confirmation
- [ ] Result decryption
- [ ] Error handling (rejected transactions, network errors)
- [ ] Mobile responsiveness
- [ ] Loading states

## 🗺️ Development Roadmap

### Phase 1: Enhanced Privacy Features (Q2 2025)
- [ ] **Encrypted Question Content**: Store question text encrypted on-chain
- [ ] **Zero-Knowledge Proofs**: Prove assessment traits without revealing responses
- [ ] **Selective Disclosure**: Share specific traits without full answer exposure
- [ ] **Anonymous Submissions**: Submit responses via relayer without wallet linkage

### Phase 2: Social & Analytics (Q3 2025)
- [ ] **Trait Matching**: Find compatible users based on encrypted traits
- [ ] **Aggregate Statistics**: Compute analytics without individual data exposure
- [ ] **Private Leaderboards**: Compare traits while preserving privacy
- [ ] **NFT Certificates**: Mint trait NFTs as verifiable credentials

### Phase 3: Advanced Analytics (Q4 2025)
- [ ] **ML-Powered Insights**: Machine learning on encrypted data using FHEVM
- [ ] **Multi-Dimensional Analysis**: Expand to 16-type framework (MBTI-style)
- [ ] **Temporal Tracking**: Monitor trait evolution over time
- [ ] **Comparative Analytics**: Benchmark against anonymized population data

### Phase 4: Platform Expansion (Q1 2026)
- [ ] **Custom Assessment Builder**: Enable encrypted assessment creation
- [ ] **Data Marketplace**: Trade access to anonymized assessment data
- [ ] **DAO Governance**: Community-controlled assessment library and algorithms
- [ ] **Cross-Chain Deployment**: Expand to Polygon, Arbitrum, Optimism

### Phase 5: Enterprise Solutions (Q2 2026)
- [ ] **HR Integration**: Private employee assessments for team building
- [ ] **Academic Research**: Privacy-preserving psychological studies
- [ ] **Healthcare Applications**: Mental health screening with confidentiality
- [ ] **Government Services**: Citizen surveys with guaranteed anonymity

### Technical Improvements
- [ ] Gas optimization (batch operations, storage patterns)
- [ ] Frontend unit and integration tests
- [ ] Accessibility (WCAG 2.1 AA compliance)
- [ ] Internationalization (i18n support)
- [ ] Progressive Web App (PWA) capabilities
- [ ] IPFS hosting for fully decentralized frontend
- [ ] GraphQL API for historical data queries
- [ ] Mobile native applications (React Native)

### Research & Innovation
- [ ] **Homomorphic ML**: Train models on encrypted assessment data
- [ ] **Federated Learning**: Collaborative model training without data sharing
- [ ] **Quantum-Resistant Encryption**: Future-proof cryptographic upgrades
- [ ] **Layer 2 Integration**: Reduce costs with zkRollups or Optimistic Rollups

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit changes**: `git commit -m 'Add amazing feature'`
4. **Push to branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Standards

- Write tests for all new features
- Follow existing code style (enforced by ESLint/Prettier)
- Update documentation for API changes
- Use conventional commits for clear history
- Add comments for complex cryptographic operations

### Community Guidelines

- Be respectful and inclusive
- Focus on constructive feedback
- Prioritize user privacy and security
- Report vulnerabilities privately to maintainers

## 📄 License

This project is licensed under the **BSD-3-Clause-Clear License**.

License terms:
- ✅ Commercial use allowed
- ✅ Modification allowed
- ✅ Distribution allowed
- ✅ Private use allowed
- ❌ No patent grant
- ❌ No trademark grant

See the [LICENSE](LICENSE) file for complete details.

## 🔐 Security

### Vulnerability Reporting

If you discover a security vulnerability, please **do not** open a public issue. Instead:

1. Email security@[your-domain].com with details
2. Provide steps to reproduce
3. Allow 90 days for patch before public disclosure

### Security Practices

**Smart Contracts**
- Audited by [Audit Firm Name] (coming soon)
- Follows OpenZeppelin security patterns
- No upgradeable proxies (immutable contracts)
- Minimal access control (single owner)

**Frontend**
- No private key storage in browser
- Signature requests clearly explained to users
- HTTPS-only in production
- CSP headers configured
- No third-party analytics tracking user behavior

**Infrastructure**
- Environment variables never committed to git
- API keys rotated regularly
- Infura endpoints rate-limited
- Decryption happens client-side only

## 📚 Documentation & Resources

### Technical Documentation

- **FHEVM Documentation**: [https://docs.zama.ai/fhevm](https://docs.zama.ai/fhevm)
- **Hardhat Guides**: [https://hardhat.org/getting-started](https://hardhat.org/getting-started)
- **Wagmi Documentation**: [https://wagmi.sh](https://wagmi.sh)
- **Viem Documentation**: [https://viem.sh](https://viem.sh)

### Community Resources

- **GitHub Issues**: [Report bugs or request features](https://github.com/donald-campos542m/Confidential-assessment/issues)
- **GitHub Discussions**: [Ask questions and share ideas](https://github.com/donald-campos542m/Confidential-assessment/discussions)
- **Zama Discord**: [https://discord.gg/zama](https://discord.gg/zama) - FHE community
- **Twitter**: [@YourHandle] - Project updates

### Additional Resources

- **Example Deployment**: [https://confidentialassessment.app](https://confidentialassessment.app) (coming soon)
- **Video Tutorial**: [YouTube walkthrough] (coming soon)
- **Technical Blog**: [Medium articles explaining architecture] (coming soon)

## 🙏 Acknowledgments

- **Zama Team**: For developing FHEVM and making homomorphic encryption accessible
- **Hardhat Team**: For the excellent development framework
- **WalletConnect & RainbowKit**: For seamless wallet integration
- **Ethereum Community**: For building the decentralized web
- **Contributors**: Everyone who helps improve this project

## 📊 Project Status

- **Current Version**: 0.1.0
- **Status**: Beta (Testnet)
- **Network**: Sepolia Testnet
- **Last Updated**: September 2025
- **Mainnet Launch**: TBD (pending audit)

### Deployment Status

- ✅ Smart Contracts: Deployed on Sepolia
- ✅ Frontend: Deployed on [hosting platform]
- ⏳ Mainnet: Awaiting security audit
- ⏳ Mobile App: In development

---

**Built with ❤️ and 🔐 for a privacy-preserving future**

*Disclaimer: This is experimental software. Use at your own risk. Always verify contract addresses before interacting with smart contracts. Never share your private keys.*
