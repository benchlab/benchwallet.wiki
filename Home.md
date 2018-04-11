# Welcome to the BenchWallet Documentation

We worked hard on developing a cross-platform multicurrency crypto wallet that was not only secure but beautiful and easy to use as well. Considering all of these underlying goals, BenchWallet uses a plethora of different software packages and technologies to bring it all together for the everyday user. This documentation is a bit technical, so for everyday users it may be a bit complex. If that's you and you prefer an easier way of finding answers to your questions, head on over to [Bench support](https://docs.getbench.com/wallet/) at the [official Bench website](https://getbench.com).

## Table Of Contents
- Welcome <br>
-- BenchWallet Introduction<br>
--- Cross Platform, MultiCurrency Wallet<br>
--- Available Platforms<br>
--- The Developers<br>
<br><br>
#### Key Storage
--- About ReactCoin<br>
--- Storage Diagram <br>
--- State Of The Keys<br>
<br><br>
-- Wallet Backups <br>
--- Mnemonic Strategy <br>
---<br>
<br><br>
-- Decentralization <br>
--- EOS Powered <br>
--- Smart Contracts <br>
--- Bench Open APIs <br>
<br><br>
-- Utilization of Blockchains / Currencies <br>
--- Bitcoin Introduction & Integrations <br>
---- Bitcoin Introduction <br>
---- Bitcoin Blockchain Data <br>
---- bitcoinlib-js <br>
<br><br> 
--- Litecoin Introduction & Integrations <br>
---- Litecoin Introduction <br>
---- Litecoin Blockchain Data <br>
---- litecorelib-js <br>
<br><br>
--- Ripple Introduction & Integrations <br>
---- Ripple Introduction <br>
---- Ripple Blockchain Data <br>
---- ripple-lib <br>
<br><br>
--- BitShares Introduction & Integrations <br>
---- BitShares Introduction <br>
---- BitShares Blockchain Data <br>
---- BitSharesjs <br>
<br><br>
--- EOS Introduction & Integrations <br>
---- EOS Introduction <br>
---- EOS Blockchain Data (Testnet) <br>
---- EOSjs <br>
<br><br>
--- Ethereum Introduction & Integrations <br>
---- Ethereum Introduction <br>
---- Ethereum Blockchain Data <br>
---- Ethereum Application Functions <br>
---- Web3.js <br>
<br><br>
--- STEEM Introduction & Integrations <br>
---- STEEM Introduction <br>
---- STEEM Blockchain Data <br>
---- STEEM Cash Application Functions <br>
---- steem-js <br>
<br><br>
--- Bitcoin Cash Introduction & Integrations <br>
---- Bitcoin Cash Introduction <br>
---- Bitcoin Cash Blockchain Data <br>
---- Bitcoin Cash Application Functions <br>
---- bitcoincashjs <br>
<br><br>
--- Dash <br>
---- Dash Blockchain Data <br>
--- Price Data Within Bench <br>
--- Currency Roadmap <br>
<br><br>
-- Our Vision <br>



## Key Storage

We wrote our own React component, that we also open sourced, called [ReactCoin](https://github.com/benchlab/reactcoin). We use ReactCoin throughout most of our Bench applications for securely storing your private keys in cookies. Being that BenchWallet is closed source, we felt the need to explain BW's private key storage in-depth. Where else do you start with a crypto wallet? 





