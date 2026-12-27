# SRC-63: NFT ownership registry

Project files of the reference contract of [SIP-63](../../SIP/sip-63.md), ready to be imported into [SmartC Studio](https://smartc-studio.signum-network.dev/).

| File in `signum-nft-registry.zip` | Content |
| --- | --- |
| `signumnft-registry.smart.c` | Source code in SmartC |
| `signumnft-registry.asm` | Compiled assembly |
| `signumnft-registry.labels.json` | Names and formats of the memory slots; marks `registrar` as deploy parameter |
| `deployments.inspect.json` | Watchlist with the contracts on mainnet and testnet |

## Import into SmartC Studio

1. Download [`signum-nft-registry.zip`](./signum-nft-registry.zip). Do not unpack it.
2. Open <https://smartc-studio.signum-network.dev/> in a desktop browser.
3. Click **Import project** on the start page and select the ZIP file.

The Studio creates a project named `signum-nft-registry` with all four files. Everything stays in your browser.

## Verify the live contract

1. Open `signumnft-registry.smart.c` and click **Compile**.
2. Compare the code hash with the live contract. Both MUST be `5731840049659959155`.

The live contract on mainnet is [7396805537704757103](https://chain.signum.network/address/7396805537704757103). Open `deployments.inspect.json` to look at its memory and maps in the inspector.

## Read the registry

No Studio and no transaction needed, any node answers:

```
# Number of NFTs of an account
https://europe.signum.network/api?requestType=getATMapValue&at=7396805537704757103&key1=2&key2=<account ID>

# NFTs of an account
https://europe.signum.network/api?requestType=getATMapValues&at=7396805537704757103&key1=<account ID>&value=1&firstIndex=0&lastIndex=99
```

Use the numeric account ID, not the `S-...` address.

## Deploy your own registry

You only need this to run a separate registry, for example on testnet. To read NFT owners, use the live contract.

1. Click **Connect Wallet** and choose **Connect to Testnet**. This needs the XT Wallet browser extension.
2. Open the deploy page with **Deploy** and enter the account of your registrar as parameter `registrar`.
3. Click **Deploy Contract** and confirm in XT Wallet. The deploying account becomes the creator, which cannot be changed later.
4. Allow the code hash of SRC-40 NFTs: send the message `[3, 15155055045342098571, 1]` with at least 0.65 SIGNA from the creator account.
5. Report owners from the registrar account with `[1, count, 0, 0, nftId, ownerId, ...]`.

The messages and their rules are described in [SIP-63](../../SIP/sip-63.md). Read its security considerations before using a registry in production.
