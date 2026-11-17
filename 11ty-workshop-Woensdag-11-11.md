# 11ty
**Wat is 11ty?**
- Een static site generator (ssg) die op node.js draait net als SVK. maar het werkt toch anders.
Templates en content wordt geschreven  in bv md, liquid, html of js.
Dit wordt omgezet bij het buoden naar losse html bestanden in een map (_site). Deze map zet je online. Er draait geen server meer die paginas maakten standaard stuuurt 11ty geen js naar de browser


## Opdracht 1 - Onderzoek en discussieer (20 min)

Doe deze oefening met je tafel, schrijf de antwoorden op het bord.

Voor- en nadelen van 11ty:

**PROS**
- Snelle perfomance: prebuilf statische html zonder zware client side JS, maakt het makkelijker voor hoge scores  op Google Lighthouse
-Flexibele template gebruik: supports meerdere gemixte templating lngs zoals md, nunjucks, liq
- Geen framework lockin: je kan gebruik maken van normale HTML/CSS
-lichtgewicht: Een 11ty-project heeft weinig dependencies en vrijwel geen configuratie nodig. Voor de bezoeker blijft de pagina klein, omdat je alleen meestuurt wat je er zelf in zet.
- Goedkoop en simpel te hosten. De output is een map met statische bestanden. Die kun je overal gratis of goedkoop hosten, bijvoorbeeld op Netlify, Vercel of GitHub Pages. Je hebt geen server nodig.

**CONS**
-Weinig structuur: de installatie zelf is snel, maar 11ty schrijft weinig voor. Hoe je je mappen indeelt, welke templatetaal je kiest en hoe je CSS en JavaScript bundelt, moet je allemaal zelf bepalen. Daardoor heb je in het begin meer zoekwerk, en dat zoekwerk wordt groter omdat de documentatie verspreid is over veel pagina’s.
-DEV-centric: je moet kennis hebben van de command line , node js, git (In principe geen probleem voor ons FDND-ers
-Statische gelimiteerd: Dynamische features hebben externe client side scripts nodig

## bronnen
https://medium.com/@lloydsutton/the-power-of-simplicity-my-experience-building-a-website-with-11ty-7d7f103ce133
https://www.aleksandrhovhannisyan.com/blog/eleventy-the-good-the-bad-and-the-possum/


## Voor wat voor soort projecten wordt 11ty vooral ingezet?

11ty werkt het best voor websites waarvan de content vooral gelezen wordt en niet per bezoeker of per moment verandert. Blogs, portfolio’s, documentatiesites, marketing- en landingspagina’s, websites van kleine bedrijven of evenementen, en informatieve overheidssites.

## Denk je dat 11ty een goed framework zou zijn voor jouw eigen project?
 Waarom (niet)?
Ons Project heeft heel veel dynamische, user created content, denk maar aan foto's uploaden en leuk vinden( hartje geven/starren).
De content verandert telkens en daar is 11ty niet zo goed in.

Waar zou het wel werken?
De landings-pagina blijft normaal bijna hetzelfde en kan opzicht wel statisch gemaakt worden. Het moet goed vindbaar en snel geladen worden. Dus sveltekit past beter bij ons project.