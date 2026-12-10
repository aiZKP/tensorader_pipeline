# Tensorader (Bittensor subnet 7) status

Live page: https://aizkp.github.io/tensorader_pipeline

What it shows:

- whether the competition is running or stopped
- the score needed to be paid (the 21st best score), and the best score
- what one registration costs right now
- the top miners, and one chosen miner when set
- news: owner announcements (headline only), changes in the subnet's code, chain settings, stops and resets

How it works: `index.html` is a static page. It reads `status.json` from the `data` branch of this repository.
A small service refreshes that file every 5 minutes from the subnet's public leaderboard, public chain storage and
the subnet's public repository. The `data` branch always holds a single commit.

Independent page. Not run by the subnet. TAO figures are estimates from public numbers.
