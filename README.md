# bas1w
0x35Ab7Ad4969E3eeE69B697cB26237E24EB2275Ab
import time
from collections import defaultdict

import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 50

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


class WalletProfile:

    def __init__(self):
        self.sent = 0
        self.received = 0
        self.unique_tokens = set()

    def features(self):
        return np.array([
            self.sent,
            self.received,
            len(self.unique_tokens)
        ])


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Building wallet similarity index...\n")

    last_block = w3.eth.block_number

    wallets = defaultdict(WalletProfile)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                for log in logs:

                    token = log["address"]

                    sender = decode_address(
                        log["topics"][1]
                    )

                    receiver = decode_address(
                        log["topics"][2]
                    )

                    if sender != ZERO:

                        wallets[sender].sent += 1
                        wallets[sender].unique_tokens.add(
                            token
                        )

                    if receiver != ZERO:

                        wallets[receiver].received += 1
                        wallets[receiver].unique_tokens.add(
                            token
                        )

                addresses = list(wallets.keys())

                X = np.array([
                    wallets[a].features()
                    for a in addresses
                ])

                similarity = cosine_similarity(X)

                print("\n===== Similar Wallets =====\n")

                for i in range(min(10, len(addresses))):

                    scores = []

                    for j in range(len(addresses)):

                        if i == j:
                            continue

                        scores.append(
                            (
                                addresses[j],
                                similarity[i][j]
                            )
                        )

                    scores.sort(
                        key=lambda x: x[1],
                        reverse=True
                    )

                    print("Wallet:", addresses[i])

                    for addr, score in scores[:3]:

                        print(
                            f"  {addr} "
                            f"({score:.3f})"
                        )

                    print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
