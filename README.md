import os
import time
from web3 import Web3

RPC_URL = os.getenv("RPC_URL")
PRIVATE_KEY = os.getenv("PRIVATE_KEY")
CONTRACT_ADDRESS = os.getenv("CONTRACT_ADDRESS")

if not all([RPC_URL, PRIVATE_KEY, CONTRACT_ADDRESS]):
    raise RuntimeError(
        "Set RPC_URL, PRIVATE_KEY and CONTRACT_ADDRESS."
    )

w3 = Web3(Web3.HTTPProvider(RPC_URL))

if not w3.is_connected():
    raise ConnectionError("RPC connection failed.")

account = w3.eth.account.from_key(PRIVATE_KEY)

ABI = [
    {
        "inputs": [{"internalType": "uint256", "name": "newPrice", "type": "uint256"}],
        "name": "updatePrice",
        "outputs": [],
        "stateMutability": "nonpayable",
        "type": "function",
    },
    {
        "inputs": [],
        "name": "getPrice",
        "outputs": [
            {"internalType": "uint256", "name": "currentPrice", "type": "uint256"},
            {"internalType": "uint256", "name": "timestamp", "type": "uint256"},
        ],
        "stateMutability": "view",
        "type": "function",
    },
]

contract = w3.eth.contract(
    address=Web3.to_checksum_address(CONTRACT_ADDRESS),
    abi=ABI
)

def update_price(value: int):
    nonce = w3.eth.get_transaction_count(account.address)

    tx = contract.functions.updatePrice(
        value
    ).build_transaction({
        "from": account.address,
        "nonce": nonce,
        "chainId": w3.eth.chain_id,
        "gas": 100000,
        "maxFeePerGas": w3.to_wei(30, "gwei"),
        "maxPriorityFeePerGas": w3.to_wei(1, "gwei"),
    })

    signed = account.sign_transaction(tx)

    tx_hash = w3.eth.send_raw_transaction(
        signed.raw_transaction
    )

    print("Submitted:", tx_hash.hex())

    receipt = w3.eth.wait_for_transaction_receipt(
        tx_hash
    )

    print("Confirmed in block:", receipt.blockNumber)


def read_price():
    price, timestamp = contract.functions.getPrice().call()

    print(
        f"Price: {price} | "
        f"Updated: {timestamp}"
    )


read_price()

# Example update:
# update_price(2500)
