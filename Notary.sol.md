What is a notary ?
Notary is an officer who is appointed by state/central government to legalise an instrument (document ) 

What function of notary are we looking at ?
We are looking at proof of existence . 

How is it different from traditional process? 
The client does not want to share critical and confidential information even to the notary but wants to legalise it . We can solve this by blind proof of existence by hashing the document. And then storing the hash on the blockchain. We will be using swarm to decentralise the code and the smart contract . 

Beginners guide on how to create the dapp 
2parts : 1. The solidity code 
2. Front end 

For deployment of the solidity code , deployed using 
Metamask : connects your browser to the ethereum node 
Ganache : connects to metamask to add test ether to your account 
run on any testnet using remix ide . Works fine.

However for front end dev , used truffle framework , set up TestRPC and run unbox truffle webpack command. Then under the contracts add the solidity code . now in the migrations folder inside deploycontracts.js  file create a variable for notary.sol  . call it through deploy . 



Question 
1. How to pass parameters t hash and fee through truffle ?


