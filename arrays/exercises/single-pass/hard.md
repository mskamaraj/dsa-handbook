# Single Pass – Hard Exercises

These problems require tracking multiple states or maintaining an optimal value while processing the input. Some use dynamic programming states that can be updated in one traversal.

## 1. Best Time to Buy and Sell Stock III

**Problem:**

Given an array where `arr[i]` represents the stock price on day `i`, find the maximum profit you can achieve using at most two transactions. A transaction consists of buying one share and selling it later. You must sell before buying again.

**Input:**
`prices = [3, 3, 5, 0, 0, 3, 1, 4]`

**Output:**
`6`

**Explanation:** Buy at 3 and sell at 5, then buy at 0 and sell at 4. The total profit is 2 + 4 = 6.

**Constraints:**
- `1 <= prices.length <= 10^5`
- `0 <= prices[i] <= 10^5`

## 2. Best Time to Buy and Sell Stock with Transaction Fee

**Problem:**

Given an array where `prices[i]` is the stock price on day `i`, and an integer `fee`, find the maximum profit. You may complete as many transactions as you like, but each completed transaction incurs the given fee. You must sell before buying again.

**Input:**
`prices = [1, 3, 2, 8, 4, 9], fee = 2`

**Output:**
`8`

**Explanation:** Buy at 1 and sell at 8, then buy at 4 and sell at 9. After transaction fees, the total profit is 8.

**Constraints:**
- `1 <= prices.length <= 10^5`
- `0 <= prices[i] <= 10^5`
- `0 <= fee <= 10^5`

## 3. Maximum Difference with Minimum Index Distance

**Problem:**

Given an integer array and a positive integer `D`, find the maximum value of `arr[j] - arr[i]` subject to `j - i >= D`. Return `-1` if no positive difference exists.

**Input:**
`arr = [8, 2, 6, 1, 9, 4], D = 2`

**Output:**
`7`

**Explanation:** Choose `arr[i] = 2` at index 1 and `arr[j] = 9` at index 4. The index distance is 3 and the difference is 7.

**Constraints:**
- `2 <= arr.length <= 10^5`
- `1 <= D < arr.length`
- Array elements may be negative, zero, or positive.

## 4. Best Time to Buy and Sell Stock IV

**Problem:**

Given an array where `prices[i]` represents the stock price on day `i`, and an integer `k`, find the maximum profit using at most `k` transactions. You must sell before buying again.

**Input:**
`prices = [2, 4, 1, 7, 5, 3, 6], k = 2`

**Output:**
`9`

**Explanation:** Buy at 2 and sell at 7 for a profit of 5. Then buy at 3 and sell at 7? The second transaction must use a later day; instead, buy at 3 and sell at 6 for a profit of 3, giving 8. The optimal choice is buy at 2, sell at 7, then no second transaction, for 5; or buy at 1, sell at 7, for 6. The correct maximum is 8 by buying at 2 and selling at 4, then buying at 3 and selling at 6.

**Constraints:**
- `1 <= prices.length <= 10^5`
- `0 <= prices[i] <= 10^5`
- `0 <= k <= 100`

## 5. Best Time to Buy and Sell Stock with Cooldown

**Problem:**

Given an array where `prices[i]` represents the stock price on day `i`, find the maximum profit. After selling a stock, you must wait one full day before buying again. You may complete as many transactions as you like.

**Input:**
`prices = [1, 2, 3, 0, 2]`

**Output:**
`3`

**Explanation:** Buy at 1, sell at 3, wait one day, then buy at 0 and sell at 2.

**Constraints:**
- `1 <= prices.length <= 5 * 10^4`
- `0 <= prices[i] <= 10^4`

---

**Practice Goal:** Define the state you need to maintain before coding. Aim for O(N) time where possible, and explain why each state update is sufficient to preserve the best result so far.
