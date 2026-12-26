# Editorial notes

How the list is written and maintained, so later edits keep the same rules.

## Who reads it

A person who wants to copy other traders and compares where to do it, a person who runs several accounts and needs a copier between them, and a developer who wants to run or study an open-source copier.

## Meanings considered for the intro

1. Copy trading exists in several markets that rarely meet in one list: crypto exchanges, on-chain venues, prediction markets, stocks and forex. **Chosen, carried by the tagline.**
2. There are three different jobs: following a trader, copying between your own accounts, and checking a trader first. **Chosen, carried by the tagline (platforms, copiers, analytics).**
3. A copied trader can lose, and a listing is not advice. **Chosen, as the second line.**
4. Copy bots are a common disguise for key stealers. **Chosen, as the pointer to the safety section and as a contributing rule.**
5. The links are checked. **Chosen, as a dated sentence.**
6. Number of entries. Dropped: it changes with every edit and says nothing about fit.
7. Returns and win rates of traders. Dropped: they come from the vendors and cannot be checked here.
8. Fees. Dropped: they change, and the contributing rules keep prices out.

## Tagline variants

1. A curated list of copy trading platforms and tools.
2. Copy trading for crypto, stocks and forex, sorted by market.
3. Where to copy traders, and how to check them first.
4. A curated list of places to copy trades: exchanges, DEXs, prediction markets and brokers.
5. Copy trading platforms, bots and copiers, link-checked and without referral links.
6. A curated list of social trading networks, copy trading platforms and trade copiers.
7. Follow a trader, mirror an account, check a wallet: tools for copy trading.
8. A curated list of copy trading tools for every market.
9. Copy trading platforms, open-source copiers and safety research in one list.
10. A curated list of copy trading software for traders and developers.
11. A curated list of copy trading platforms, trade copiers and trader analytics for crypto, prediction markets, stocks and forex. **Winner.**

Why 11 won: it follows the awesome-list form ("A curated list of ..."), names the three jobs (platforms, copiers, analytics) and the markets a reader filters by. Variant 8 claims every market, which no list can promise. Variants 3 and 7 are lively but do not say what the entries are. Variant 5 puts the rules in the tagline; they belong in the contributing guide.

## Sections

Platforms come first, grouped by market, because the market decides which accounts a reader can use. Copiers between accounts follow, then open-source tools, then analytics for checking a trader, then safety and research. Within a section the most relevant entries come first.

## How open-source copiers were checked

Each repository was cloned and its code searched for unexpected network hosts, obfuscated or downloaded code, webhooks and the handling of keys; license, last commit and README were read too. This is a static look, not a security audit.

## Review log

### 2026-12-27

First version. Links were opened with a plain request and, where a site blocks those, in a browser.

Moved here from proposals to [Awesome Crypto Trading](https://github.com/suenot/awesome-crypto-trading): HyperWhale, HyperTape, DexTrading and TraderSpy.

Left out:

- CoinEx: ceased operations on 22 December 2026.
- Zignaly: closed its platform.
- BullX: trading was disabled in June 2026.
- Drift vaults: the current status after the exploit of April 2026 could not be confirmed.
- BloFin, Mizar and Myfxbook AutoTrade: the pages could not be opened for a check.
- BitMEX, Bitunix, Kraken, HTX and 3Commas: no working copy trading page was found.
- Axiom, Photon, BONKbot, Betmoar and Terminal: copy trading was not confirmed on their sites.
- mt4-trade-copy and open-sol-bot: no commit within the last 12 months.
- Repositories without a license, with a single commit or with only a template README.
