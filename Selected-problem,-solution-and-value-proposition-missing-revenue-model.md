# Sprint 1 – Solution Context and Design
---
 
## 1. Problem, Solution, Revenue Model & Value Proposition
 
### Selected Problem

People frequently need to organize in-person meetings with friends, family or colleagues who start from different locations across a city. Choosing where to meet is harder than it looks: a place that is convenient for one person can mean a long, costly trip for another. Deciding fairly requires comparing travel time, transportation options, schedules and personal preferences for every participant at the same time.

Because groups usually solve this informally the process is slow and often unfair for some of the friends. During our MS2 research we identified recurring pain points: unequal travel effort, repeated and circular discussions, last minute changes and difficulty finding suitable alternatives when the first option doesn't work. 
 
### Proposed Solution
 
We propose a mobile application that helps groups meeting from different starting locations choose the most practical and fair place to gather.

The application takes as input the participants starting location, their transportation information and their preferences or constraints. With this data it evaluates candidate meeting areas considering the travel time and distance for every participant not just raw geographic distance and searches for a balanced point that minimizes large differences in travel effort across the group.

It doesn't return a only coordinate, the app shows practical places nearby that are compatible with the group's preferences. It also shows the travel information for each participant and lets the group compare options, vote and select a location together.

## Main Features
- Group meeting creation
- Starting location selection for each participant
-Smart, balanced meeting area recommendation
- Practical place recommendations based on group preferences
- Group decision and voting

### Revenue Model
 

 
### Value Proposition
 
The application helps groups find a meeting place that is practical and fair for everyone, instead of simply calculating a geographical midpoint. The value rests on three pillars:
- **Faster**: Reduces the time spent discussing locations, checking maps separately, sharing options through chat and comparing routes manually.
- **Fairer**: Reduce extreme travel diferrence and situations where the same person always travels the largest distance.
- **More convenient**: Deliver actual and accesible places compatble with the group's preference.

---
 
## 2. PAS – Problems, Alternatives and Solutions
 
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
 
---
 
## 3. Context Canvas
 
<img alt="context drawio" src="https://github.com/user-attachments/assets/2e3ed102-7417-4394-8b79-a54a6cf16021" />

 
---
 
## 4. Personas
 
### 4.1 Prospective Personas
 
#### Persona 1 - Peter Parker

<img width="942" height="1017" alt="image" src="https://github.com/user-attachments/assets/ceeafae6-e13d-4ffd-af10-56f11ee1e68e" />

#### Persona 2 - Ned Leeds

<img width="942" height="1017" alt="persona_moviles" src="https://github.com/user-attachments/assets/567a7dcb-ac43-400f-b1ea-9aab76aa59ef" />

#### Persona 3 - Michelle Jones (MJ)

<img width="942" height="1017" alt="Persona3-1" src="https://github.com/user-attachments/assets/26ea6dc4-8a51-46ce-9f36-228b328738d5" />
 
 
### 4.2 Analytics Persona - Otto Octavius
 
<img width="942" height="1017" alt="PersonaSemana4 drawio" src="https://github.com/user-attachments/assets/41d804bc-4d49-4059-a30f-38ef01be5100" />

 
---
 
## 5. Empathy Maps (4 Total)

### Empathy Map 1 - Juan
<img width="740" height="503" alt="image" src="https://github.com/user-attachments/assets/10ae3a9f-358a-4b70-be83-ba4bfefe4151" />

### Empathy Map 2 - Chester
Chester is a student who hangs out with his friends every weekend, but lives far away from them.
<img width="734" height="508" alt="image" src="https://github.com/user-attachments/assets/f5627b4d-2ee5-458d-a696-9a89ddc620dc" />

### Empathy Map 3 - Lucia
<img width="730" height="502" alt="image" src="https://github.com/user-attachments/assets/d2e7415d-7dee-4cf4-bcdc-472032b751a3" />

### Empathy Map 4 - Shakira
<img width="732" height="494" alt="image" src="https://github.com/user-attachments/assets/8afdc320-4c30-4aa2-ab46-0c113c950ecc" />

### Empathy Map 5 - Mariana
<img width="739" height="500" alt="image" src="https://github.com/user-attachments/assets/2906247f-36d6-4be5-88a0-595a686eff7c" />

### Empathy Map 6 - Catalina
<img width="739" height="507" alt="image" src="https://github.com/user-attachments/assets/ef8d25ba-08b9-4d17-bb93-235ee6218e13" />

---
 
## 6. Business Questions
 
### Type 1: App's telemetry
 
| Number | Question | Why this is a type 1 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
| 1. | What is the average time required for the app to calculate and display a meeting point recommendation? | It is a Type 1 question because it measures the app's telemetry, specifically the response time of one of its main functionalities. | The answer can be used to identity perfomance issues and determine whether the meeting point recommendation process needs to be optimized |
| 2. |  |  |  |

 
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
| 4. | | | |
 
### Type 4: Benefits from data
| Number | Question | Why this is a type 4 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
|1. | What are the most frequently selected meeting areas and locations according to users' historical meeting data? | It identifies patterns in the data collected from users' meeting decisions and preferences, generating insights that provide value beyond the app's direct functionality. | The answer can be used to identify popular meeting areas, improve future recommendations, and make data-driven decisions based on users' location preferences. Additionally, this data regarding the meeting trends could provide value to third party or external partners (such as restaurants, businesses, shopping centers, transportation services, etc) by helping them understand which areas are frequently used as meeting points. This information could support decisions regarding services, promotions or resource allocation to these specific areas.  |
| 2. | | | |
 
### Type 5
| Number | Question | Why this is a type 5 Question? | Expected usage of the Answer | 
| --- | --- | --- | --- | 
|1. | How do users' location preferences and interaction patterns affect the acceptance rate of meeting point recommendations? | It combines multiple types of business questions, Type 2 because it analyzes the user experience and satisfaction with recommendations, Type 3 because it evaluates the effectiveness of the recommendation feature, and Type 4 because it identifies patterns from users' behavioral and location data. | The answer can be used to improve the recommendation algorithm, personalize future meeting point suggestions, and identify which factors have the greatest influence on users' acceptance of recommendations. |
|2. | | | |
 
--- 
## 7. VD Map
#TODO: Actualizar con las nuevas preguntas
---
 
## 8. Functional Scenarios
 
---
 
## 9. Quality Scenarios
| # | Scenario Name | Quality Attribute | App Status and Context | Change in Context | System Reaction |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |
| 7 | | | | | |
| 8 | | | | | |
| 9 | | | | | |
| 10 | | | | | |
| 11 | | | | | |
| 12 | | | | | |


## 10. Ethics Video
