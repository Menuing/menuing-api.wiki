# Sprint Review Title (10-12-2018)

## Work Scheduled/Performed

| Action  | Brief Description  | Completed  
|---|---|---|
| REST API |  Finish the rest API |  Yes |
| Machine Learning Algorithm | Machine learning made with pandas, sklearn, numpy to create an algorithm that tells the probability to like a recipe |  Yes |
| Flask API |  Create an API done with framework Flask, to query over the ML algorithm. |  Yes |
| Android | Remake the user interface and use the API to get recipes |  Yes |
| Angular | Finish the admin web application |  Yes |

## Burn-down Graph

![Burndown](https://i.imgur.com/puVJaaW.png)

*Adrià: Pretty nice burndown. We did it well.*


## Burn-up (Release) Graph

![BurnUp](https://i.imgur.com/SeWdfOd.png)

*Adrià: We should divide better the story points.*

## Client Improvements 

For the conclusions, we need to reflect improvement points reflected by our customer. 

| Client Improvement  | Description |
|---|---|
| Calculate the preferred recipes for the user, not in real time | Now we have problems loading the page, because it prepares the recipe in real time. |
| Black screen when recharging any screen that interacts with the API | When a user enters to an screen that interacts with API twice or more, it shows a black screen. |
| Register should charge the user that has been registered and not the previous logged. | Actually it loads the previous user. |
| Register should redirect to tastes screen. | It will be more usable. |
| Say that server is down when a 404 error from the HTTP request. | Actually it shows an ugly and black screen. |