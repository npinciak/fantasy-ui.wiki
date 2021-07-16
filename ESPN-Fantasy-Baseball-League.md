# How To

_**:baseball: Only supports MLB season as of 3/1/2021**_

* Navigate to your fantasy league on ESPN, and retrieve your `leagueId` from the URL query param

  * Ex: `https://fantasy.espn.com/baseball/team?leagueId=*myleagueId*&seasonId=2021&teamId=x`

* Add your `leagueId` to your localhost URL

  * Ex: `http://localhost:4200/espn/mlb/*myleagueId*`

* Add your `leagueId` to your environment file