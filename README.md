<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <!-- <title>FairLaunchPad - Decentralized Fair Launch Platform</title> -->
  <meta name="description" content="Decentralized fair launchpad inspired by PinkSale, focused on trustless, fully on-chain token launches." />
</head>

<body>

<h1>🚀 FairLaunchPad — Decentralized Fair Launch Platform</h1>

<p>
<strong>FairLaunchPad</strong> is a decentralized, fully on-chain launchpad smart contract designed to support
<strong>fair token launches</strong> with secure, trustless, and feature-rich functionality.
Inspired by platforms like <strong>PinkSale</strong>, but strictly focused on
<strong>Fair Launch mechanics</strong> — no whitelist, no private rounds, no early access.
</p>

<p>
⚖️ <strong>Fair Launch</strong> means everyone has an equal opportunity to participate during the sale window.
</p>

<hr />

<h2>📌 Table of Contents</h2>
<ul>
  <li>Overview</li>
  <li>Features</li>
  <li>Tech Stack</li>
  <li>Smart Contract Architecture</li>
  <li>Usage</li>
  <li>Deployment</li>
  <li>Security Notes</li>
  <li>License</li>
</ul>

<hr />

<h2>📖 Overview</h2>

<p>
<strong>FairLaunchPad</strong> allows token creators to launch presales without intermediaries using
a factory-based architecture.
</p>

<ul>
  <li>Fully on-chain</li>
  <li>Non-custodial</li>
  <li>Enforced by immutable smart contract rules</li>
</ul>

<p>The protocol supports:</p>
<ul>
  <li>ETH & ERC-20 based presales</li>
  <li>Automated liquidity provisioning on DEXs</li>
  <li>Fair launch enforcement</li>
  <li>Liquidity locking & vesting</li>
</ul>

<p>
Designed to be <strong>multi-chain EVM compatible</strong>, deployable on
Ethereum, BNB Smart Chain, Polygon, and more.
</p>

<hr />

<h2>✨ Features</h2>
<ul>
  <li>✅ Fair Launch Only (no whitelist, no private sale)</li>
  <li>✅ ETH or ERC-20 payment tokens</li>
  <li>✅ Auto-listing on DEXs (Uniswap, PancakeSwap, etc.)</li>
  <li>✅ Liquidity auto-locking with configurable duration</li>
  <li>✅ Token vesting for project owners (team tokens)</li>
  <li>✅ Optional vesting for buyers</li>
  <li>✅ Burn unsold tokens after sale</li>
  <li>✅ Soft cap / Hard cap configuration</li>
  <li>✅ Min / Max buy limits</li>
  <li>✅ Anti-bot & fair launch validations</li>
  <li>✅ Fully on-chain & non-custodial</li>
  <li>✅ Admin fee withdrawal</li>
  <li>✅ Multi-chain EVM compatible</li>
</ul>

<hr />

<h2>📜 Smart Contract Architecture</h2>

<pre>
FairLaunchFactory
 ├── creates     → FairLaunch
 ├── validates   → fair launch rules
 ├── manages     → platform fees
 └── tracks      → active launches

FairLaunch
 ├── accepts     → ETH / ERC-20 contributions
 ├── enforces    → caps & limits
 ├── adds        → liquidity to DEX
 ├── locks       → LP tokens
 ├── burns       → unsold tokens
 └── distributes → claimable / vested tokens
</pre>

<hr />

<h2>🚀 Usage</h2>

<h3>1️⃣ Create a Fair Launch</h3>
<p>
Project owner calls <code>createFairLaunch(...)</code> from the factory contract with:
</p>
<ul>
  <li>Sale token address</li>
  <li>Soft cap / Hard cap</li>
  <li>Sale start & end time</li>
  <li>Liquidity percentage</li>
  <li>Liquidity lock duration</li>
  <li>Vesting configuration (optional)</li>
</ul>

<h3>2️⃣ Buyers Participate</h3>
<p>
During the sale window, any wallet can participate:
</p>

<pre>
buy{value: amount}();
</pre>

<h3>3️⃣ Post-Sale Actions</h3>
<ul>
  <li>Liquidity added to DEX</li>
  <li>LP tokens locked</li>
  <li>Unsold tokens burned</li>
  <li>Vesting schedules activated</li>
  <li>Tokens become claimable</li>
</ul>

<hr />

<h2>📦 Deployment</h2>

<pre>
git clone https://github.com/your-username/decentralized-fairlaunch-launchpad.git
cd decentralized-fairlaunch-launchpad

npm install
npx hardhat compile
npx hardhat run scripts/deploy.js --network bsc
</pre>

<p>
Supported networks: Ethereum, BNB Smart Chain, Polygon, and other EVM-compatible chains.
</p>

<hr />

<h2>🔐 Security Notes</h2>

<p>
⚠️ <strong>Not audited by default</strong>. Perform a professional security audit before production use.
</p>

<ul>
  <li>Reentrancy protection</li>
  <li>Liquidity lock enforcement</li>
  <li>Token approval validation</li>
  <li>Cap enforcement</li>
</ul>

<p>
Uses OpenZeppelin libraries:
<code>ReentrancyGuard</code>, <code>SafeERC20</code>, <code>Ownable</code>
</p>

<hr />

<h2>📄 License</h2>
<p>
Licensed under the <strong>MIT License</strong>.
</p>

</body>
</html>
