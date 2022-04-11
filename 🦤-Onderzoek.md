Tijdens het maken van deze deeltaak, ben ik gaan onderzoeken wat voor technieken mogelijk zijn om mijn CRUD Form (Create, Read, Update & Delete) enhanced te maken. Hierbij heb ik onderzocht wat verschillende browsers kunnen. Met behulp van caniuse.com, heb ik onderzocht wat voor technieken mogelijk zijn.

De core van mijn applicatie was dat je de form sws moet kunnen posten en dat je user feedback krijgt.

Voor het maken van deze deeltaak ben ik begonnen met onderzoeken welke features en technieken ik kon gebruiken. Hiervoor heb ik de website caniuse.com gebruikt om te kijken welke features ik kon gebruiken en welke niet.

## 🗺️ Resultaten caniuse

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

## 🍑 CSS
Om mijn CSS goed te regelen voor anderen browsers heb ik gebruik gemaakt van speciale media queries. Dit heb ik gedaan voor oudere versies van IE.
```css
@media screen and (min-width:0\0) and (min-resolution: 72dpi) {
  label {
    font-size: 11px;
    top: -.3em;
    transform: translateY(0);
  }
}

@media \0screen {
  label {
    font-size: 11px;
    top: -.3em;
    transform: translateY(0);
  }
}
```

## 📣 JavaScript

Sommige browsers hebben geen support voor XMLHttpRequest. Daarom moet er een feature check gedaan worden om te kijken of het form op de server moet worden afgehandeld. Daarom heb ik feature checking gebruikt in de client side code.

Client side:
```js
function onSubmit(e) {
  if(!form.checkValidity()) return

  if(window.XMLHttpRequest) {
    var author = prepareForInsert(getFormValues())
    var xhr = new XMLHttpRequest()
    xhr.onreadystatechange = function(e) {
      if(xhr.status === 200 && xhr.readyState === 4) {
        var res = JSON.parse(xhr.responseText)
        console.log(res.data);
      }
    }

    xhr.setRequestHeader('Content-Type', 'application/json')
    xhr.open('POST', 'https://scrollbook.api.fdnd.nl/v1/author')
    xhr.send(author)

    e.preventDefault()
  }

}
```
Wanneer er geen XMLHttpRequest support is of JavaScript staat uit, dan word alles door de server geregeld.
Server side: 
```js
.post('/', (req, res)=>{
  const {name, surname, initials, date_of_birth} = req.body
  
  // Checking for any errors
  let errors = []
  if(!verifyDate(date_of_birth)) errors.push('Date of Birth not valid')
  const hasEmptyValues = checkNotEmpty([name, surname, initials, date_of_birth])
  if(hasEmptyValues) errors.push('Please fill out all fields')

  //Proceeding if there are not errors
  if(errors.length <= 0) {
    const author = JSON.stringify({name, surname, initials, date_of_birth: reverseDate(date_of_birth)})
    const options = {
      method: 'POST',
      body: author,
      headers: {
        'Content-Type': 'application/json'
      }
    }
    fetch('https://scrollbook.api.fdnd.nl/v1/author', options)
    .then(response => response.json())
    .then(data => {
      res.render('result', {
        title: 'Scrollbook CRUD | Author',
        data: data.data
      })
    })
    .catch(err => {
      errors.push('Oops, something went wrong!')
      errors.push(err)
      res.render('result', {
        title: 'Scrollbook CRUD | Author',
        errors: errors
      })
    })
  } else {
    res.render('result', {
      title: 'Scrollbook CRUD | Author',
      errors: errors
    })
  }
})
```