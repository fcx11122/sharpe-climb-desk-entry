# Sharpe Climb Desk Entry

Entry joining the make.fun Sharpe-ratio climb desk round (17-24 Dec 2026).
Bounty: https://make.fun/bounty/desk-sharpe-climb-20261217

## Prepared strategy change (one finding)

Variance-forecast smoothing in the joint book (`strategy/joint-book.js`):
raise the long-run variance weight `LONG_RUN` to 0.85 and lower the
lasting-lift share `LASTING_LIFT` to 0.65, so the book sizes positions
against a steadier variance estimate instead of chasing the current
trend level's excess variance. No other constants, no new code paths;
the strategy stays deterministic and causal.

Rationale: the open pull requests on the campaign repository cluster on
anchor/reference reweighting, wider no-trade bands, faster drift fading
and thin-pool penalties. None of the 66 open PRs at preparation time
touches the variance-ahead mix, so this change is not a duplicate of a
queued finding. Smoother variance input should cut position churn driven
by transient volatility spikes while keeping gross exposure, which is
the kind of small, correlated improvement the paired check can credit.

Note: the change itself is submitted on the desk / as a pull request
against the campaign repository, touching only `strategy/**/*.js` and
`docs/changes/*.md`, per the bounty rules. This entry repository holds
only DESK.json, this README and the licence, as required.
