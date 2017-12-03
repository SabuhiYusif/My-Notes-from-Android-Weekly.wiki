# The art of staging a rollout (Publishing android app) 
Staged rollout or progressively rollout is a way for your update to reach only a percentage of your users, which you can increase over time.   
 
This lets us release an update only to a small subset of the user base, monitor its stability or any other metric of interest, and decide whether to roll out the update to more users, to wait for more data to come in, or to halt the rollout altogether.

![Staged Rollout](https://cdn-images-1.medium.com/max/800/1*Zi-tRLxtsRmPs1OFm7G7ig.png)  

* From your perspective, users who take part in the staged rollout (i.e. that receive the update) are chosen randomly; there is no way for you to target users based on some property
* From a user’s perspective, there is no way of telling if they received a regular update or an update from a staged rollout
* Every new staged rollout uses a potentially different user group (again, users are selected in a random fashion)
* Staged rollouts can only be used in production (no alpha or beta channel)
* Staged rollouts can only be used when updating an existing app
* There is almost no minimum percentage, you can target as low as 0.01%  

If everything goes well, you will start a staged rollout, monitor the metrics and keep increasing the percentage until you reach 100%.  

… but what if something goes wrong?   

Say that one of the metrics you’re monitoring is off, or you check the user reviews and you see some complaints on a specific topic. In order to prevent more users from potentially experiencing wrong behaviors, you can halt (as in, pause) the rollout. **Users in the staged rollout that haven’t installed the new version will no longer be able to receive the update and will only have access to the last fully published version.** 

### My Personal Notes  
Staged rollout has only advantages if your app is severely broken and requires some proper fixing that takes quite some time. You will then start all over again with another rollout and see from there.   

As said there is no way for you to choose the target users that receive an update. But for example, if your app has 10,000 active users and your staged update reaches 10% of them which is 1,000. After some time you realize that 1,000 users having an issue with the app and then you solve the problem but not sure if it will fix the error or not. In this case, you can create a new release over incomplete staged rollout. And you can set percentage 5% which is 500. The good side of this is 500 users will be chosen among 1,000 users that received the update in the first publish. By this way, you can understand from 500 users whether your solution fixed the bug or not.