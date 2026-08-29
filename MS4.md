# Micro Sprint 4 - Integrating Analytics

## 1. Description of the problem and the proposed solution

### Problem Description
The problem we have identified centers on the difficulty of finding and agreeing on a meeting place with friends who are far from our current location. So, when we want to meet up with our friends, we find that everyone is in different parts of the city and has different preferences and budgets. This problem becomes even more complex the larger the group of friends is, since reaching a compromise that everyone agrees on can be very tedious.

### Proposed solution Description
The solution we propose is a mobile app capable of finding a middle ground between the locations of all the members of a group of friends. This app takes into account each member’s preferences, such as the maximum amount of money they’re willing to spend, the maximum distance they’re willing to travel, the mode of transportation they’re willing to use, and the places they prefer to visit. This app would use the location sensor to determine the exact location of the users and then use the information from the entire group to find the most convenient places for everyone and put them to a vote among the group of friends.

## 2. Analytics Persona

<img width="942" height="1017" alt="PersonaSemana4 drawio" src="https://github.com/user-attachments/assets/41d804bc-4d49-4059-a30f-38ef01be5100" />


## 3. Problems-Alternative-Solutions (PAS)

|Title | Problems | Alternative | Solutions |
|--- |--- |--- |---|
| 1. Inefficiency of selecting a meeting place. | Choosing a central point that works for everyone is quite exhausting and inefficient. | To put the choice of a meeting point into a vote and decide by majority. | A series of locations that, depending on the day, are equidistant in terms of travel time from everyone.|
| 2. Little information on what can be done. | If the main plan is cancelled, it is unclear what to do once everyone arrives at the meeting point.| Search social networks or apps for nearby places that might be useful.| Provide a list of places categorized by the type of activity available, including costs and distance, if that information is available.|
| 3. Unequal travel effort between participants. | Some meeting locations require one person to travel much farther or spend considerably more time commuting than the others. | Compare router manually in navigation apps and negotiate which person is willing to travel more. | Recommend meeting locations by comparing estimated travel times and transportation options for every participant, prioritizing more balanced alternatives. |
| 4. Difficulty adapting when conditions change. | A selected meeting point may become inconvenient because of traffic, transportation problems, weather or a participant changing location. | Discuss a new meeting place through messaging apps and manually search for another option. | Recalculate and suggest alternative meeting points when relevant conditions or participants locations change. |
| 5. Limited budget for the outing. | Some participants may have a limited budget, making certain meeting places or activities inaccessible or uncomfortable for part of the group. | Discuss individual budgets through the group chat or choose the cheapest option suggested by one of the participants. | Allow participants to define a budget range and recommend meeting places and activities that are affordable and suitable for the group. |
| 6. Difficulty finding the relevant group conversation. | Users may belong to multiple group chats, making it difficult to quickly find the conversation where the outing was planned and access the relevant information. | Search manually through messaging applications to find the correct group and review previous messages for the meeting details. | Centralize meeting information, participants, selected locations, and related decisions within the application so users can easily access all relevant information in one place. |
| 7. Lack of reminders about planned outings. | Participants may forget the date, time, or location of a planned meeting, especially when the outing is organized several days in advance. | Rely on messages in the group chat or manually create a reminder or calendar event. | Provide automatic reminders and notifications before the meeting, including the confirmed time, location, and relevant travel information. |
| 8. Lack of familiarity with the city | Users may not be locals of the city or not know it very well, resulting in them having a hard time planning | Let the other people that they want to meet with plan the hangout | A suggestion system for the people according to preferences alongside navigation to these places |
| 9. A very busy schedule | Having a very busy schedule might make difficult the planned outing, specially the more people that are involved| Set a date, time and place in advance (plenty of time) and try to adjust other personal events around this date | A system that cross-checks the schedule of multiple people and proposes places and times to meet up according to availability |
| 10. Difficulty dealing with transportation preferences. | Participants may have different needs or preferences, like walking, public transportation, cycling, or driving, making some meeting places less convenient for some. | Discuss transportation routes and travel options with the group using a map. | Allow participants to specify their preferred transportation methods and recommend meeting places that provide suitable transportation options for the group. |
| 11. Difficulty finding activities that match the group's shared interests. | Even when participants agree on a meeting area, it can be difficult to find an activity that everyone is interested in doing. | Ask participants individually what they would like to do and manually search for activities that overlap between their interests. | Allow participants to select their interests and suggest activities or places based on the group's shared interests, then allow the group to vote on the preferred options. |
| 12. Difficulty finding accessible meeting places. | Some places may not meet the accessibility needs of all participants, such as wheelchair access, accessible restrooms, elevators, or other requirements. | Manually research accessibility information for each potential meeting place or ask the group to suggest accessible locations. | Allow participants to specify accessibility requirements and recommend places that meet the group's accessibility needs. |

## 4. Context Canvas 
<img alt="context drawio" src="https://github.com/user-attachments/assets/2e3ed102-7417-4394-8b79-a54a6cf16021" />



## 5. Business Questions

### Type 1: App's telemetry
| Number | Question | Why this is a type 1 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
| 1. | What is the average time required for the app to calculate and display a meeting point recommendation? | It is a Type 1 question because it measures the app's telemetry, specifically the response time of one of its main functionalities. | The answer can be used to identity perfomance issues and determine whether the meeting point recommendation process needs to be optimized |


### Type 2: Direct user experience improvement
| Number | Question | Why this is a type 2 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
| 1. | How many meeting point recommendations do users usually review before selecting one? | It analyzes how users interact with the recommendation process and can reveal whether the first suggestions are useful enough. | Improve the ranking of meeting point recommendations so users can choose a suitable option faster. |
| 2. | Which step of the meeting planning process takes users the longest to complete? | It focuses on identifying friction during the user experience. | Simplify or redesign the steps that require the most time or effort from users. |
| 3. | At which step do users most frequently abandon the meeting planning process? | It analyzes where users experience difficulties or lose interest while using the app. | Identify problematic screens or interactions and improve the overall planning flow. |
| 4. | Which meeting point recommendations are most frequently rejected by users before making a final choice? | It helps understand whether the recommendations presented by the app match the users needs and expectations. | Improve how meeting points are ranked and presented to provide more relevant recommendations. |

### Type 3: Features analysis
| Number | Question | Why this is a type 3 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
| 1. | Which core functionality is used the less per week?| Analyze the fuctionalities and informs about keeping, improving, or removing features.| Low-usage core functionalities can be redesign, dimplified, or deprioritized, allowing to docus on the most valuable features.|
| 2. | What percentage of daily active users interact with the "map search" feature compared with the list of locations? | It evaluates user adoption of specific features to guide product management decisions on whether to keep, redesign, or deprecate a feature.| Validate if the most used feature can be improved, and searching the ways to improved the other one. |
| 3. | Which transportation related filters are used most frequently when users search for a metting point | It is a Type 3 question because it helps determine which filters are valuable and which ones may need to be updated, added or removed | Use the results to improve the filtering features and prioritize the transportation options that users find most useful |

### Type 4: Benefits from data
| Number | Question | Why this is a type 4 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
|1. | What are the most frequently selected meeting areas and locations according to users' historical meeting data? | It identifies patterns in the data collected from users' meeting decisions and preferences, generating insights that provide value beyond the app's direct functionality. | The answer can be used to identify popular meeting areas, improve future recommendations, and make data-driven decisions based on users' location preferences. |


### Type *
| Number | Question | Why this is a type * Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
|1. | How do users' location preferences and interaction patterns affect the acceptance rate of meeting point recommendations? | It combines multiple types of business questions, Type 2 because it analyzes the user experience and satisfaction with recommendations, Type 3 because it evaluates the effectiveness of the recommendation feature, and Type 4 because it identifies patterns from users' behavioral and location data. | The answer can be used to improve the recommendation algorithm, personalize future meeting point suggestions, and identify which factors have the greatest influence on users' acceptance of recommendations.|



## 6. Visualization Data Map

<img width="1200" height="700" alt="VDFinal" src="https://github.com/user-attachments/assets/242d45a7-0a45-4a98-8a7a-580ebc5f085d" />
[More clear image here](https://github-production-user-asset-6210df.s3.amazonaws.com/136988495/643013065-242d45a7-0a45-4a98-8a7a-580ebc5f085d.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20260829%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260829T061658Z&X-Amz-Expires=300&X-Amz-Signature=9c950d532e0aaa4bfb3ecd70341309f229775a057619f8ded2c125584e675452&X-Amz-SignedHeaders=host&response-content-type=image%2Fpng)
