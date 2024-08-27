Welcome to the StackingPointsSystem wiki!!


* Background job will update score every minutes
* Calculate score test cases on ScoreCalculatorTests.cs

# API

## [GET] /Leaderboard
Description: Get top 300 most score users
Response
```
[
  {
    "name": "Name66",
    "rank": 1,
    "scores": 10431000
  }
  ...
]
```

## [GET] /User/Assets?userId=1 
Description: Get user current assets
Response
```
{
  "score": 6293000,
  "rank": 1331,
  "balances": {
    "Apple": 9
  }
}
```
## [Post] /User/Deposit?userId=1 
Description: User deposit asset
Request body
```
{
  "kiwi": 1,
  "apple": 1,
  "banana": 1
}
```
## [Post] /User/Withdraw?userId=1 
Description: User withdraw asset
Request body
```
{
  "kiwi": 1,
  "apple": 1,
  "banana": 1
}
```


# DB schema
![image](https://github.com/user-attachments/assets/f08ed411-4523-4342-8e86-05464d5c684d)
