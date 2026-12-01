I like doing long-distance running for exercise.

[Leetcode profile](https://leetcode.com/u/ryankento/)

---
runtime: shiny
output: html_document
---

### LC 4122 Solution

```{r echo = FALSE}
class Solution:
    def earliestActivationTimes(self, n: int, edges: list[list[int]], requiredSignals: list[int]) -> list[int]:
        """
        graph is directed
        node 0 is active at time 0, everything else is inactive

        answer[n] = latest ime to receive last required signal
        """

        neighbors = [[] for _ in range(n)]
        for u, v, delay in edges:
            neighbors[u].append((v, delay))

        received = [0] * n
        ans = [-1] * n
        done_count = 0
        
        heap = [(0, 0)]

        sent_first = False
        while heap:
            t, u = heappop(heap)
            # print(t, u)
            received[u] += 1
            if (u == 0 and not sent_first) or (u != 0 and received[u] == requiredSignals[u]):
                sent_first = True
                        
                for v, delay in neighbors[u]:
                    if v != 0 and received[v] < requiredSignals[v]:
                        heappush(heap, (t + delay, v))
            
                ans[u] = t
                done_count += 1
                if done_count == n:
                    break
        # ans[0] = 0
        return ans
```



# **My Dog**

![A picture of my dog under the tablew](mai_chan.webp)


