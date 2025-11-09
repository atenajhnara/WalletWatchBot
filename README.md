# 💰 Wallet Alert Bot | ربات هشدار کیف پول بلاکچینی

A smart bot that monitors an Ethereum wallet using the Etherscan API,  
and sends real-time Telegram alerts whenever a new transaction (deposit or withdrawal) occurs.

ربات هوشمندی که یک کیف پول اتریوم را از طریق Etherscan API پایش می‌کند  
و در صورت وقوع تراکنش جدید (واریز یا برداشت)، به‌صورت خودکار در تلگرام هشدار ارسال می‌کند.

---

## 🧠 Technologies Used | تکنولوژی‌های استفاده‌شده

- Python 3.10+  
- requests (ارتباط با API اتراسکن و تلگرام)  
- python-dotenv (مدیریت کلیدها و مقادیر محیطی)  
- Etherscan API (دریافت تراکنش‌ها)  
- Telegram Bot API (ارسال هشدار)

---

## ⚙️ How It Works | نحوه کار

1. Bot reads wallet address and keys from .env.  
2. Every minute (or a custom interval), it fetches recent transactions via Etherscan API.  
3. If a new transaction is detected, the bot sends a formatted alert message to Telegram.  

مراحل کار:  
1. آدرس کیف پول و کلیدها از فایل .env خوانده می‌شوند.  
2. ربات در بازه‌های زمانی مشخص (مثلاً هر ۶۰ ثانیه)، تراکنش‌ها را از Etherscan API می‌گیرد.  
3. اگر تراکنش جدیدی شناسایی شود، پیام هشدار حاوی جزئیات (مقدار ETH، آدرس‌ها و هش تراکنش) به تلگرام فرستاده می‌شود.

---

## 🧩 Key Code Structure | ساختار اصلی کد

```python
# --- Send Telegram Message ---
def send_telegram(msg):
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    payload = {"chat_id": CHAT_ID, "text": msg}
    requests.post(url, data=payload, timeout=5)

# --- Fetch Transactions from Etherscan ---
def get_transactions():
    url = f"https://api.etherscan.io/api?module=account&action=txlist&address={address}&sort=desc&apikey={API_KEY}"
    response = requests.get(url)
    data = response.json()
    return data["result"] if data["status"] == "1" else []

# --- Monitor Wallet Activity ---
def monitor_wallet():
    seen_tx = set(tx['hash'] for tx in get_transactions())
    while True:
        time.sleep(CHECK_INTERVAL)
        for tx in get_transactions():
            if tx['hash'] not in seen_tx:
                seen_tx.add(tx['hash'])
                value = int(tx['value']) / 1e18
                msg = f"💰 New transaction: {value} ETH"
                send_telegram(msg)