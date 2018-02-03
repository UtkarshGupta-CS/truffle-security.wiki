Welcome to the truffle-security wiki!

This documentation is a work in progress.

The only integration in truffle security box right now is of Solium linting. The default configuration files are provided.

## Installation & Usage
- Install Truffle globally

        npm install -g truffle
<br>

- Download the box. This also takes care of installing the necessary dependencies.

        truffle unbox UtkarshGupta-CS/truffle-security
<br>

- Enter the boilerplate

        cd truffle-security
<br>

- Install npm dependencies

        npm install
<br>

- Compile the Contracts

        truffle compile
<br>

- Deploy the compiled contracts

        truffle migrate
<br>

- Linting the Solidity Contracts

        npm run lint:sol
<br>