import os
import json
from web3 import Web3
from eth_abi import abi as eth_abi  # Для кодирования данных

# Настройки
PRIVATE_KEY = os.environ.get('PRIVATE_KEY')  # Твой приватный ключ (0x...)
RPC_URL = 'https://mainnet.optimism.io'
ROUTER_ADDRESS = Web3.to_checksum_address('0x6131B5faE19EA4f9D964EAc0408E4408b66337b5')  # Meta Aggregation Router V2 на Optimism
WETH_ADDRESS = Web3.to_checksum_address('0x4200000000000000000000000000000000000006')
USDC_ADDRESS = Web3.to_checksum_address('0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85')
AMOUNT_IN = Web3.to_wei(0.1, 'ether')  # 0.1 WETH для свапа
MIN_AMOUNT_OUT = 0  # Минимальный output (расчет slippage в коде)
SLIPPAGE = 0.05  # 5% tolerance
DEADLINE = 3600  # 1 час (в секундах от now)

# ABI фрагмент для роутера (ключевые функции)
ROUTER_ABI = [
    {
        "inputs": [
            {"internalType": "address", "name": "tokenIn", "type": "address"},
            {"internalType": "address", "name": "tokenOut", "type": "address"},
            {"internalType": "uint256", "name": "amountIn", "type": "uint256"},
            {"internalType": "uint256", "name": "amountOutMin", "type": "uint256"},
            {"internalType": "address payable", "name": "to", "type": "address"},
            {"internalType": "bytes", "name": "data", "type": "bytes"}
        ],
        "name": "swap",
        "outputs": [{"internalType": "uint256", "name": "amountOut", "type": "uint256"}],
        "stateMutability": "payable",
        "type": "function"
    },
    {
        "inputs": [
            {"internalType": "address", "name": "spender", "type": "address"},
            {"internalType": "uint256", "name": "allowance", "type": "uint256"}
        ],
        "name": "approve",
        "outputs": [{"internalType": "bool", "type": "bool"}],
        "stateMutability": "nonpayable",
        "type": "function"
    }
]
ERC20_ABI = [
    {
        "constant": False,
        "inputs": [
            {"name": "_spender", "type": "address"},
            {"name": "_value", "type": "uint256"}
        ],
        "name": "approve",
        "outputs": [{"name": "", "type": "bool"}],
        "type": "function"
    },
    {
        "constant": True,
        "inputs": [],
        "name": "allowance",
        "outputs": [{"name": "", "type": "uint256"}],
        "type": "function"
    }
]

# Подключение
w3 = Web3(Web3.HTTPProvider(RPC_URL))
account = w3.eth.account.from_key(PRIVATE_KEY)
print(f"Подключено к сети: {w3.is_connected()}")
print(f"Адрес аккаунта: {account.address}")

# Контракты
router = w3.eth.contract(address=ROUTER_ADDRESS, abi=ROUTER_ABI)
weth_contract = w3.eth.contract(address=WETH_ADDRESS, abi=ERC20_ABI)

# Одобрение токенов, если нужно
allowance = weth_contract.functions.allowance(account.address, ROUTER_ADDRESS).call()
if allowance < AMOUNT_IN:
    approve_tx = weth_contract.functions.approve(ROUTER_ADDRESS, AMOUNT_IN).build_transaction({
        'from': account.address,
        'nonce': w3.eth.get_transaction_count(account.address),
        'gas': 100000,
        'gasPrice': w3.to_wei('0.1', 'gwei')  # Адаптируй под текущий газ
    })
    signed_approve = w3.eth.account.sign_transaction(approve_tx, PRIVATE_KEY)
    approve_hash = w3.eth.send_raw_transaction(signed_approve.rawTransaction)
    w3.eth.wait_for_transaction_receipt(approve_hash)
    print(f"Одобрение отправлено: {approve_hash.hex()}")

# Данные для свапа (простой вызов без кастомной агрегации; для полной — используй off-chain quote)
# Для реального использования: Получи quote от API Kyber (https://aggregator-api.kyberswap.com/optimism/api/v1/routes?tokenIn=...&tokenOut=...&amountIn=...)
# Здесь симулируем базовый swap (data=b'' для direct swap)
data = b''  # Или закодированные данные агрегации из API
min_amount_out = int(AMOUNT_IN * (1 - SLIPPAGE))  # Простой расчет; используй реальный quote
deadline_timestamp = int(w3.eth.get_block('latest')['timestamp']) + DEADLINE

# Транзакция свапа
swap_tx = router.functions.swap(
    WETH_ADDRESS,
    USDC_ADDRESS,
    AMOUNT_IN,
    min_amount_out,
    account.address,  # to
    data
).build_transaction({
    'from': account.address,
    'value': 0,  # Если input ETH, то укажи value
    'nonce': w3.eth.get_transaction_count(account.address),
    'gas': 300000,
    'gasPrice': w3.to_wei('0.1', 'gwei')
})

signed_swap = w3.eth.account.sign_transaction(swap_tx, PRIVATE_KEY)
swap_hash = w3.eth.send_raw_transaction(signed_swap.rawTransaction)
receipt = w3.eth.wait_for_transaction_receipt(swap_hash)
print(f"Свап выполнен! Hash: {swap_hash.hex()}")
print(f"Газ использован: {receipt.gasUsed}")
print(f"Проверь на https://optimistic.etherscan.io/tx/{swap_hash.hex()}")
