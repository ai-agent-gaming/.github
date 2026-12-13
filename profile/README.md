![AI Agent Gaming · Playing cards, Go stones, and a spade-shaped robot](https://raw.githubusercontent.com/ai-agent-gaming/.github/main/profile/banner.png)

# AI Agent Gaming

We build AI agents for card and board games. In Dou Dizhu, we study how an agent can maximize its average score without seeing the other players’ cards.

## ddz_ai · Three-player Dou Dizhu

**You’ve been dealt 17 cards. Should you bid three points?** The highest bidder becomes the landlord. The other two players team up to beat them. A higher bid raises the stakes for everyone.

Our `ddz_ai` agent uses its own hand and the public bidding and play history to recommend a bid or a play through an HTTP API.

| Question | How we approach it |
| --- | --- |
| How much should I bid? | The agent compares the expected score for passing with the expected score for each legal bid. |
| Should I beat the last play or pass? | A model ranks legal moves. The agent can then try several ways of distributing the unseen cards and simulate the next few turns. |
| Is a new strategy better? | We replay the same deals with the strategies in different seats and compare average scores. This reduces the influence of luck and seat position. |

[Read the ddz_ai documentation](https://github.com/ai-agent-gaming/ddz_ai#readme) · Requires access to the private repository.
