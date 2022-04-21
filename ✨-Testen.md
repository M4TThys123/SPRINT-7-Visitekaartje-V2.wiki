Het testen en intergreren heb ik eigenlijk tijdens het hele proces gedaan. Telkens al had ik grote aanpassing gemaakt test ik deze eerst lokaal via de live-server van Visual Studio Code, vervolgens commit & push ik de aanpassingen naar GitHub repo. Vervolgens kijk ik via GitHub pages of mijn aanpassing hetzelfde zijn als op de live server.

Bugs:
Op de live server had ik geen problemen met het laden van de background images
```css
.background-image{
    background-image: url(/assets/afb/background.png);
}

.section-img{
    background-image: url(/assets/afb/NFT-v2.png);
}
```
Echter werkte deze code niet op github pages. Ik had eerst één . neer gezet omdat de url van de img niet klopt, maar dit was niet genoeg.

```css
.background-image{
    background-image: url(../assets/afb/background.png);
}

.section-img{
    background-image: url(../assets/afb/NFT-v2.png);
}
```
Op deze wijze werkt de code wel!