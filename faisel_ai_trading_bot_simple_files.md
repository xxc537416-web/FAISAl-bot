# FAISEl Ai bot - সাধারণ ফাইলগুলো

নীচে প্রতিটি ফাইল আলাদা করে দেখানো হয়েছে, ZIP/GUI এর প্রয়োজন নেই। সরাসরি লোকাল ফোল্ডারে `.py`/`.env`/`requirements.txt` করে সংরক্ষণ করুন।

---

## 1) .env
```
PASSWORD_HASH=REPLACE_WITH_BCRYPT_HASH
BOT_NAME=FAISEl Ai bot
ALPACA_API_KEY=YOUR_ALPACA_API_KEY
ALPACA_API_SECRET=YOUR_ALPACA_API_SECRET
BASE_URL=https://paper-api.alpaca.markets
ACCOUNT_BALANCE=10000
RISK_FACTOR=0.01
```

## 2) generate_hash.py
```python
import bcrypt
import getpass
pw = getpass.getpass("Enter password to hash: ")
hashed = bcrypt.hashpw(pw.encode(), bcrypt.gensalt(12))
print("Use this as PASSWORD_HASH in .env:\n")
print(hashed.decode())
```

## 3) auth.py
```python
import os
import getpass
from functools import wraps
from dotenv import load_dotenv
import bcrypt

load_dotenv()
BOT_NAME = os.getenv('BOT_NAME','FAISEl Ai bot')
PASSWORD_HASH = os.getenv('PASSWORD_HASH')

def verify_password(pw):
    try:
        return bcrypt.checkpw(pw.encode(), PASSWORD_HASH.encode())
    except:
        return False

def prompt_for_password():
    return getpass.getpass(f"[{BOT_NAME}] Password: ")

def authenticate_interactive(attempts=3):
    for i in range(attempts):
        pw = prompt_for_password()
        if verify_password(pw):
            print(f"✔ Authentication successful. Welcome to {BOT_NAME} ✅")
            return True
        else:
            print("✖ Wrong password. Try again.")
    print("❗ Authentication failed.")
    return False

def requires_auth(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        if authenticate_interactive():
            return func(*args, **kwargs)
        else:
            raise PermissionError("Authentication failed.")
    return wrapper
```

## 4) main_bot.py
```python
from auth import authenticate_interactive

def start_bot():
    print("Starting FAISEl Ai bot ...")
    # এখানে আপনার AI bot modules ইনিশিয়ালাইজ করুন
    print("Bot modules initialized (streaming, model, plotting ...)")

if __name__ == '__main__':
    if authenticate_interactive():
        start_bot()
```

## 5) requirements.txt
```
python-dotenv
bcrypt
alpaca-trade-api
pandas
numpy
matplotlib
mplfinance
tensorflow
```

---

এই ৫টি ফাইল যথেষ্ট **সাধারণ ও সরল প্রারম্ভিক সিস্টেম** হিসেবে। আপনি চাইলে এখানে পরবর্তীতে **streamer.py, features.py, model.py, executor.py, logger.py, viz.py** যোগ করতে পারবেন।

