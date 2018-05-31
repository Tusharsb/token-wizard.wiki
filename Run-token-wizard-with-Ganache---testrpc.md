1. [Install and run testnet of ethereum blockchain](https://github.com/trufflesuite/ganache-cli)using ganache-cli
```
sudo npm install -g ganache-cli
ganache-cli -i 5777
```
With `-i 5777` we are telling ganache to run on `network-id` of `5777`. You can fill any number in here. The same number needs to be supplied later to `tokenwiz`. Consider running ganache in inside a `screen` so that it keeps running in background

2. Modify `./src/components/Common/config.js`. Inside the `const` `networks` add an object named `ganache` and set its value to `5777` like this :
```
const networks = {
  mainnet: 1,
  morden: 2,
  ropsten: 3,
  rinkeby: 4,
  kovan: 42,
  sokolPOA: 77,
  corePOA: 99,
  ganache: 5777
}
```

Inside `CrowdsaleConfig` const set value of `networkID` to `networks.ganache` like this
```
export const CrowdsaleConfig = {
  networkID: networks.ganache,
  showHeaderAndFooterInIframe: true
};
```

3. A Registry contract needs to be created inside your ganache (or any blockchain network you are using for that matter). Run the following in terminal :
`npm run deployRegistry`

4. Open terminal of `ganache-cli`. Note that a new contract was deployed inside `ganache`. Copy the address of this new contract and paste it inside `.env` file like this :
`REACT_APP_REGISTRY_ADDRESS='{"5777": "address-of-registry-contract-copied-from-ganache-here"}'`

5. Start `token wizard` by :
`npm start`

6. node may now begin hosting `token wizard`. Try it on your browser by navigating to `http://url-of-your-machine:3000`