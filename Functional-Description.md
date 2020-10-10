## Description
Dota 2 is one of the most popular multiplayer online battle arena (MOBA) games. The prize pool for its annual international event has reached over 38 million dollars, which broke the record of the largest prize pool in esports history. We want to create an application that provides players with useful information to help them win and boost their Dota 2 skills. We intend to provide the following information:

1. Opponents’ most commonly used heroes
2. Counter picks of opponents’ heroes
3. Recommendation of items
4. Winning chance against the opponents’ lineup 

## Usefulness

Our project acts as an extension of existing Dota 2 assistant web applications, such as [DotaBuff](https://www.dotabuff.com/). These applications are often filled with ads, and confusing interface layout that are not user-friendly. Some of the advanced functionalities are not freely accessible, which prevents new players to enhance their understanding of the game. ProBattle aims at providing the user with precise battle guides including both basic and advanced functionalities.

## Realness

Our data will be directly fetched using [OpenDota](https://docs.opendota.com/#section/Introduction) API, which provides Dota 2 related data including advanced match data extracted from match replays.

## Functionality

### Basic Functionality

#### BF1-Opponents’ most commonly used heroes

ProBattle scrapes the recent battle histories of the opponents and suggest which heroes to ban during pick/ban phase based on the query results. 

#### BF2-Recommendation of items

From the most recent battle histories of specific hero, ProBattle recommends items with the highest win-rate against the opponents’ team.

### Advanced Functionality

#### AF1-Winning Chance Prediction

Our application can predict the winning chance against the opponents’ lineup using machine learning algorithms. More concretely, each hero can be mapped to a vector in a vector space using word2vec, the lineup of a team can thereby be represented with a composition of hero vectors. We can then train a machine learning model on history match data, which takes the representation vectors of the two lineups in the match as input and output the relative win percentage.

#### AF2-Augmentation with NoSQL

Counter picks of opponents’ heroes can be conveniently stored in a graph DB, where the nodes are heroes, and the edges represent the relative win percentage between the two heroes. We can precompute the relative win percentage between each pair of heroes, and cache the results in a graph DB to accelerate the query time. The content in the graph DB can be updated periodically with recent match data.
