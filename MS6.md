# MS6

## 1. Value Proposition

### Problem

People frequently need to organize in person meeting with friends, family or colleagues who start from different locations across a city. Choosing where to meet is harder than it looks, a place that is convenient for one person can mean a long, costly trip for another. Deciding fairly means comparing travel time, transportation options, schedules and personal preferences for everyone at the same time something groups usually do informally, sharing options in a chat and checking maps separately. This makes the process slow and often unfair, producing recurring pain points. Unequal travel effort, repeated and circular discussions, last minute changes and difficulty finding suitable alternatives. The problema is that a grographic midpoint is not necessarily fair or practical for a meeting point.

### Our Solution

We propose a mobile application that helps groups meetings from different starting locations to be able to choose the most practical and fair place to gather.

The application takes as input the participants starting location, their transportation information and their preferences or constraints. With this data, it evaluates candidate meeting areas considering the travel time and distance for every participant; not just raw geographic distance and searches for a balanced point that minimizes large differences in travel effort across the group.

It doesn't return just a coordinate: the app shows practical places nearby that are compatible with the group's preferences. It also shows the travel information for each participant and lets the group compare options, vote and select a location together.

### What Makes Our Solution Different?

| Aspect | Existing map apps | Our application |
|---|---|---|
| Meeting point logic | Route you to a place you already chose | Suggests where to meet by balancing everyone's travel effort |
| Fairness | Not considered or at most a plain geographic midpoint | minimizes large differences in travel time between participants |
| Group coordination | Happens outside the app | A built in feature to let create groups to compare and vote in one place |
| Recommendations | Generic search results | Practical places filtered by the group's shared preference |
| Adaptability | Static once a place is chosen | Recalculates alternatives when conditions change |
| Multiples origins inputs | One starting point at a time | Combines all participants starting locations at once |
---

# 2. UI/UX Design

## 2.1 Color Palette

Show the colors you already selected in Figma.

| Color | Hex Code | Use |
|---|---|---|
| Primary | #582707 | Serves as the main highlighting color of the app: from text to navigation   |
| Secondary | #ED7D3A | Brings a focus to some of the buttons and areas of interest of the users |
| Accent #1 | #FFEAAE | Contrasts the main color: serves to show smaller, yet important pieces of information |
| Accent #2 | #BC7C9C | Color that highlights users and images: brings dynamicity to the app |



<img width="600" height="600" alt="Espoti Palette" src="https://github.com/user-attachments/assets/77fb3ff9-13d5-4c7c-b9c3-241915b8ac86" />


[Visualize palette on Coolors](https://coolors.co/582707-ed7d3a-ffeaae-bc7c9c)

### Why did we choose these colors?

For our color palette, we selected mostly warm colors to create an approachable, trustworthy sense of identity for the application. The combination of brown and cream provides visual comfort and neutrality (complimenting each other), while orange introduces energy and highlights key elements. The purple tone adds personality and visual variety thanks to its cool nature, creating a balance between functionality and friendliness. Overall, the palette supports the idea of meeting and connecting with people by choosing colors that convey feelings of simplicity and comfortability for the users. 

## 2.2 Typography

### Main Font

**Font:** Inter

<img width="802" height="505" alt="inter" src="https://github.com/user-attachments/assets/de7ddf49-3212-4077-9bce-ddf7ca3780f2" />

### Why did we choose these fonts?
We chose Inter because it is a clean, sans-serif typeface that ensures high legibility across any screen size without feeling cluttered. From a technical standpoint, Inter features a tall x-height, which significantly improves legibility at small text sizes and on high-density mobile and desktop displays. Its geometric yet neutral construction ensures exceptional readability across complex data-heavy interfaces, dashboards, and long-form reading contexts. Furthermore, its carefully tuned kerning and extensive OpenType feature set (including tabular numbers and stylistic alternates) make it ideal for maintaining consistent alignment and clean hierarchy in dynamic UI components.

### Secondary 

**Font:** Plus Jakarta Sans

### Why did we choose these fonts?
We choose this font as a complementary geometric sans-serif to pair with Inter. It brings a slightly warmer, friendlier, and modern personality to our app, maintaining structural harmony with Inter's clean aesthetic. Its distinct geometric character helps establish a clear visual hierarchy, keeping user interfaces engaging.

<img width="801" height="559" alt="plus" src="https://github.com/user-attachments/assets/dfa25336-3c63-4392-b8de-88843840d980" />


---

## 2.3 Icons and Images

### Icons
The icons used were chosen from a suggested set of Figma Android icons taken from the following template

<img width="550" height="539" alt="image" src="https://github.com/user-attachments/assets/57950e72-9c8f-454a-81b6-b75cb93fa868" />


### Images
These are images of the app's main tabs; for more details, go to the prototype link. 

<img width="262" height="479" alt="image" src="https://github.com/user-attachments/assets/38c0b011-cfad-4b6e-a47e-7a1de6434842" />
<img width="264" height="475" alt="image" src="https://github.com/user-attachments/assets/99b55733-6b09-433e-a002-0a970ef25ffd" />
<img width="261" height="475" alt="image" src="https://github.com/user-attachments/assets/79cb9b5f-42d3-4132-8cf1-0776644a3dec" />
<img width="263" height="478" alt="image" src="https://github.com/user-attachments/assets/e0a62d85-00b2-4c2b-8bc5-da730969fa88" />
<img width="257" height="474" alt="image" src="https://github.com/user-attachments/assets/3d946104-75c9-44d1-ac38-07736ff24a1d" />
<img width="264" height="470" alt="image" src="https://github.com/user-attachments/assets/e6cbd248-fedf-4884-8f07-c33f4558018b" />
<img width="260" height="473" alt="image" src="https://github.com/user-attachments/assets/092abf16-3e8a-4974-8e42-30c6f45590cc" />

---

## 2.4 UI Prototype

The prototype was designed in Figma, using the core screens to explain the initial approach of the application along with its scope.

### Figma Link

[Open Figma with the design](https://www.figma.com/design/hIGBydtbzmbZN9R1HJ9XZU/Prototipo-1-Moviles?node-id=0-1&t=H0RMhrtolQBdeOgC-1)

### Prototype

[Open Figma prototype](https://www.figma.com/proto/hIGBydtbzmbZN9R1HJ9XZU/Prototipo-1-Moviles?node-id=85-77&p=f&t=R3ShqG2KuGod2IzM-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=85%3A77)

---

## 2.5 Navigation

### Main Navigational Flows
<img src="https://github.com/user-attachments/assets/a8380466-1432-4f85-8ecf-5538c16ee51b" />


### Navigational Patterns

| Pattern | Where |
|---|---|
| Flat navigation | Bottom nav bar (Home, Meetings, Friends, Profile) |
| Tabs | Meetings screen: Upcoming / Previous / Canceled |
| Lateral navigation | Bottom nav destinations, Meetings tabs, Login ↔ Sign Up cross-links |
| Navigation drawer | Three stripes icon opening the side menu |
| Forward navigation (content containers) | Event cards (Restaurant Los Andes, Cafetería Doña Blanca) → Meeting Details |
| Forward navigation (buttons that advance) | "Agendar" → Create Meeting 2, "Votar" → Create Meeting 3, "Login"/"Register" → Home |
| Reverse navigation (explicit close) | "X" on Meeting Details, "Salir" button on Create Meeting 3 |
| Content-driven / experience-driven flow | Create Meeting 1 → 2 → 3 flow|
| Hierarchical navigation | Profile → Edit Profile, Welcome → Login/Register → Home |

