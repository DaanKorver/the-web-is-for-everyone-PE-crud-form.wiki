Tijdens het maken van deze deeltaak, ben ik gaan onderzoeken wat voor technieken mogelijk zijn om mijn CRUD Form (Create, Read, Update & Delete) enhanced te maken. Hierbij heb ik onderzocht wat verschillende browsers kunnen. Met behulp van caniuse.com, heb ik onderzocht wat voor technieken mogelijk zijn.

De core van mijn applicatie was dat je de form sws moet kunnen posten en dat je user feedback krijgt.

Voor het maken van deze deeltaak ben ik begonnen met onderzoeken welke features en technieken ik kon gebruiken. Hiervoor heb ik de website caniuse.com gebruikt om te kijken welke features ik kon gebruiken en welke niet.

## Resultaten caniuse

**Volledige support**
- XMLHttpRequest ✅
- display: block ✅
- margin ✅
- :hover ✅
- input type="submit" ✅
- fieldset ✅

**Mindere support**
- input type="date" ❌
- @keyframes ❌
- display: flex ❌
- transition ❌

Om dit mindere support tegen te gaan heb ik gebruikt gemaakt van feature detecting in CSS en JS. Dit heb ik op de volgende manier gedaan:

<img src="https://user-images.githubusercontent.com/30351629/162745876-ad8a5f56-e66f-497a-bff6-8622aa149750.png">