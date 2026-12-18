# AnomaPay Private Gifting

Live demo: https://dreamberry-ibrahim.github.io/anomapay-private-gifting/

A free, LLM-assisted prototype for the BNB Chain Privacy Hackathon AnomaPay track ($10,000). It plans private gifts and recurring stablecoin payments: recipient alias, amount, USDC/USDT, schedule, and private note, then generates a local SHA-256 intent reference.

## Why
Public stablecoin transfers permanently link sender, recipient, amount, and timing. AnomaPay is designed for confidential payments hiding sender, recipient, amount, and asset type. This prototype separates the human payment intent from settlement, ready for a future AnomaPay SDK/app integration on BNB Chain.

## Try it
Open the live demo, edit the gift, and click Generate private intent. Demo only: no wallet connection, deposit, trade, phone, or KYC. Nothing leaves your browser; the intent is stored in localStorage.

## Roadmap
- AnomaPay SDK/app execution flow
- Claim links and recipient notifications
- Recurring-payment approvals
- BNB Chain testnet receipts

Built by DreamBerry (@DreamBerryHQ). AI assistance disclosed. Not affiliated with Anoma or BNB Chain.
