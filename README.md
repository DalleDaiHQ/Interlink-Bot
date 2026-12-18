# Interlink Multi Bot

⚡ Automated multi-account bot for claiming Interlink Labs airdrop tokens on autopilot – now with full proxy and OTP login support.

---

## 🔗 Register Your Main Account

👉 **Referral Link:** [https://interlinklabs.ai/referral?refCode=9707162734](https://interlinklabs.ai/referral?refCode=9707162734)

---

## 🚀 Features

- 🔄 **Multi-Account Support**: Run unlimited accounts from one script
- 🕒 **Auto Claiming**: Automatically claims airdrop tokens every 4 hours
- 🛡️ **Proxy Rotation**: Smart proxy rotation for each account (HTTP, HTTPS, SOCKS4, SOCKS5 supported)
- 🔐 **Persistent Sessions**: JWT token stored per account for auto re-login
- 🔁 **OTP Verification**: Full email-based OTP flow
- 💥 **Auto Retry**: Built-in retry system for failed claims or network errors
- 📈 **Claim Timer**: Countdown for next eligible claim per account
- 📊 **Account Overview**: Real-time claim status, balance display, and timers for each account

---

## 📋 Prerequisites

- ✅ Node.js v16 or newer
- ✅ NPM v8 or newer
- ✅ At least 1 Interlink account (email verified)
- ✅ Optional: Working proxy list (recommended for multi-accounts)

---

## 🛠️ Installation

1. **Clone the repo**:
```bash
git clone https://github.com/DalleDaiHQ/Interlink-Bot.git
cd Interlink-Bot
```

2. **Install dependencies**:
```bash
npm install
```

3. **Set up proxies (optional but recommended)**:
Create a file called `proxies.txt` in the root directory, one proxy per line:

```
http://ip:port:user:pass
socks5://ip:port
ip:port:user:pass
```

Each account is assigned a proxy in order. Leave the file empty to run without proxies.

---

## 🚀 Usage

To run the bot:

```bash
node index.js
```

### On First Run for Each Account:

You’ll be prompted for:
- Email/Username
- Passcode
- OTP (check your email inbox)

Once done:
✅ Your session is saved in `token.txt` (plus `mini_token.txt` and `device.txt`)  
✅ You won’t be asked again unless the token expires

---

## 🔄 How It Works

1. Reuses the saved session in `token.txt`, `mini_token.txt` and `device.txt`
2. Rotates proxies from `proxies.txt` (if provided)
3. On a new account, prompts for your login and saves the session
4. Checks if claim is available
5. Automatically claims tokens if eligible
6. Starts countdown for next eligible time (4 hours)
7. Loops and auto claims every 4 hours — completely hands-off 🎯

---

## ⚙️ Configuration

You can adjust claim intervals or customize claim logic by editing the timing and flow inside `index.js`.

---

## 🧠 Tips

- 🛠 Create a separate proxy for each account for best safety
- 🛡 Run this in a VPS or background terminal for 24/7 farming
- ✅ Claim logs and console colors help you monitor each account

---

## 🔒 Security

- Passwords and OTPs are never saved
- Only secure tokens are saved for session persistence
- All API communication is over HTTPS

---

## ❗ Disclaimer

This tool is for educational purposes only.  
You are solely responsible for how you use this bot.  
We are not responsible for account restrictions or bans.

---

## 📄 License

Licensed under the MIT License – see the LICENSE file.

---

## 🧑‍💻 Contributors

- Developed by [DalleDai](https://t.me/dalle_dai)
- Supported by the Web3 farming community 💚

---

## 🙌 Support the Project

If this helps you, show love by:
- Using our referral link 💰
- Sharing the repo 🙌
- Reporting bugs & ideas 🧠
