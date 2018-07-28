Many people wonder what Proof of Stake is, and how it works. Instead of asking questions and having them answered individually, please try to inform yourself using the resources shown here, first. You are (by far!) not the only one having these questions, so please educate yourself first instead of asking the same set of questions _again_! ;)

**Overview:** 

* https://en.wikipedia.org/wiki/Proof-of-stake
* https://www.investopedia.com/terms/p/proof-stake-pos.asp
* http://cryptocurrencyfacts.com/proof-of-stake-pos/

**More technical (not for newbies):**

* https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ
* https://en.bitcoin.it/wiki/Proof_of_Stake
* https://bitcoinmagazine.com/articles/what-proof-of-stake-is-and-why-it-matters-1377531463/
* http://earlz.net/view/2017/07/27/1904/the-missing-explanation-of-proof-of-stake-version


**Original whitepapers:**

* Peercoin PoS: https://peercoin.net/assets/paper/peercoin-paper.pdf
* Blackcoin PoS v2: http://blackcoin.co/blackcoin-pos-protocol-v2-whitepaper.pdf
* Blackcoin PoS v3: https://bravenewcoin.com/assets/Whitepapers/Blackcoin-POS-3.pdf


# FAQ

### How can I participate in PoS?

You leave your wallet open, connected to the Internet. The amount of coins you have determines how often you will receive a reward. Additionally, if you have encrypted your wallet, you need to "unlock" it in order to be able to stake. There is usually an indicator in your wallet that will say "Staking".

### Is there a minimum amount of coins necessary to stake?

No. It will just take much longer until you get a reward, if you only have a few coins.

### Does my PC have to be online 24/7?

No. Your chance to stake is always the same. When you are offline, you will not get any rewards. Note that there is some difference between PoS v1 and PoS v2/v3!

* With PoS v1, your coins will "accumulate" stake weight when you are offline. The next time you receive a stake, the reward will be pretty large. So in total, you will get the same reward as if your wallet was running 24/7.
* On the other hand, with PoS v2 and v3, the reward does _not_ depend on the coin age, so you will always receive the same reward. In this case, the total reward will proportionally depend on the time your system was online.

### Does my wallet have to be encrypted?

No. If your wallet is not encrypted, there is no need to unlock it.

### Why does the "expected time to reward" not decrease?

Because it is just an estimation of the _average_ time you need to wait. It depends on the network weight and your local weight. If some of your coins become immature or when the network weight changes, then this number will change accordingly. If nothing changes, then this number will stay the same, since it is the _expected_ time you need to wait, on average.

### What does "immature" / "not mature" mean?

When some of your coins have staked or just arrived at your wallet, they are "disqualified" for a certain time. This is necessary for technical reasons. We call these coins "immature". After a certain time (that depends on your coin), they will become mature. Only coins that are mature can participate in staking, and are added to your local weight.

### Why is my local weight less than the number of coins I have?

See above.

### How much reward do I get?

That depends on your project. The number is usually given as the percentage of your balance that you will get per year (if you stake 24/7, that is). You can make some rough calculations like this: Let's say your coin's staking interest is `P` percent per year (`P` is a variable, e.g. 0.1 = 10%) and you have `N` coins in your wallet. Then we can do the following calculations (all of this is only an _average_!)

* You will get `N * P` coins per year.
* You will get `N * P / 365` coins per day.

If your coin uses PoS v3, and the reward size is fixed to `S` coins, we can additionally make the following calculations:

* You will get a reward `N * P / S` times per year.
* You will get a reward `N * P / 365 / S` times per day.
* The average waiting time is `1 / (N * P / 365 / S)` days.
* The number of coins you need to stake at least 365 times per year is `N = 1 / (P / 365 / S)`.

These calculations are not 100% accurate, because the curve is exponential, the new coins you earned will add to your local weight after they have become mature! But using a linear estimation here is usually good enough to get an idea.

### Why is my stake "conflicted" or "not accepted"?

You created (minted/forged) a block, and should get the reward, but some other block was added to the blockchain some seconds earlier than yours. That means your block is not included in the current blockchain. This is completely normal, the next time you may be some seconds earlier than someone else.