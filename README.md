### Dataset Design

Each row in the dataset represents one professional League of Legends match.

For each match, I define:
- team1
- team2
- match date
- league / competition
- patch
- target variable

### Target Variable

The target is defined as:

team1_win = 1 if team1 wins the match, otherwise 0

This provides a consistent binary outcome for modeling.

### Pre-Match Feature Constraint

All features must be based only on information available before the match starts.

This includes:
- Historical team performance
- Previous match statistics
- Patch and league context

To approximate recent performance, initial features will be computed using the last 10 matches for each team.

### Valid Feature Example

An example of a valid feature is:

- Average gold difference at 15 minutes over the last 10 matches

This is valid because it is computed only from past matches.

### Data Leakage (What to Avoid)

Data leakage occurs when the model uses information that would not be available before the match starts.

An example of leakage would be:

- Gold difference at 15 minutes from the same match being predicted

This information happens during the match and would artificially inflate model performance.


Data from Oracle elixir website

https://oracleselixir.com/about