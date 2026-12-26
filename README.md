# Digital Bond

A hackathon prototype where departments raise funds and investors pay them in ETH.

> **Demo only.** The payment form asks for a wallet private key. Use it only with throwaway test accounts on a local chain, never with real funds.

## Features
- Department listings with funding targets and deadlines
- Investor registration, investment requests and document upload
- Payment through Web3 and a bond page
- Department dashboard

## Tech stack
Django, web3.py, SQLite, a local Ethereum chain such as Ganache

## Run locally
Start Ganache on `http://127.0.0.1:7545`, then:

```bash
git clone https://github.com/sriraj66/Digital-Bond.git
cd Digital-Bond
python -m venv .venv && source .venv/bin/activate
pip install django "web3<6"
python manage.py migrate
python manage.py runserver
```
