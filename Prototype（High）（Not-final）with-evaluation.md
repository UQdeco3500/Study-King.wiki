# pages 
![image](https://github.com/UQdeco3500/Study-King/assets/140684413/746ca85c-0f70-4d25-bdee-4ae063fdfacc)

> This page is used for daily duration statistics，using **aware** to help user manage game time, according to the interview after the medium-precision prototype test, many users only roughly understand their own game time, and even choose to forget, resulting in inefficient time management

![image](https://github.com/UQdeco3500/Study-King/assets/140684413/9f7c0a82-1f59-4349-b3ba-beab82fc4c3d)

> This page is used for weekly duration statistics，Game duration is an intuitive reflection of users' game addiction degree. We will use activity traces to track players' game duration. At the same time, we will use Self-as-other comparison to achieve targeted reminders, so as to meet the differences in individual needs of target groups in different situations.

![image](https://github.com/UQdeco3500/Study-King/assets/140684413/1ac7ff7a-376b-4d24-a5d6-3c86d1c8b097)

> According to papers and interviews , social deficiencies expressed as need for relationship and escapism are important drivers of excessive online game playing and addiction,from a "social" perspective, methods for reducing or meet these needs should be devised. Nowadays, the social structure of teenagers has changed, which is mainly online, and games have become the main social mode of the target group. What we need to do is develop the "game friends" relationship into "online friends" and then develop their offline relationship to a certain extent. Although most interviewees would prefer to find online friends, they all expressed a desire to meet those friends offline and develop deeper relationships.Provide a **conversation** function really works，and using **location** related mobile characteristics can help to form offline relationships.

![image](https://github.com/UQdeco3500/Study-King/assets/140684413/50f7082f-c1a6-4986-a7d9-56dd2bd740fa)

> There will be a lot of personal information here, involving account binding and other related content. We don't tell users exactly what information we collect, just as teachers don't give test questions to test takers in advance, so as not to misjudge users' game addiction

# user evaluation
Most users praised the communication interface in line with most social software, but lamented the removal of the location feature, which we will be adding back, but is currently missing due to code implementation issues.

Most users are happy with the current clear pie chart and line chart, which effectively shows their playtime and helps them reflect on their playroom length. In particular, the comparison with the user average is quite meaningful

The reduction in interaction with the software has received mixed reviews from users,but some elder users recomend that as a kind of monitoring platform, we really should pay more attention to solving domain.

# Improvements
In terms of satisfying domain requirements, yes. But the actual implementation needs more experiments. Our functionality relies heavily on "activity trace", which is the basis for us to give users precise help in the "aware" aspect: to calculate the user's addiction level and then provide relevant help measures. So we decided to use the most inclusive web design (web design and SQL) for our final product.

We will add back the location-related function that users expect, and the high usage of this function is conducive to solving the problem
