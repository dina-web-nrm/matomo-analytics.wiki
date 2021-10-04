# Spårningskod för

För att spåra din trafik med hjälp av Matomo behöver du lägga till extrakod på var och en av dina webbsidor.

På de flesta webbplatser, bloggar, CMS:er osv kan du använda ett förberett insticksprogram som gör det tekniska arbetet åt dig. (Se vår lista med insticksprogram som används för att integrera Matomo .) Om det inte finns något insticksprogram kan du redigera din webbplats mallar och lägga till JavaScript spårningskoden till taggen </head> vilken ofta definieras i 'header.php', 'header.tpl' eller liknande fil för mallar.
Spårningskod (JavaScript)

Se till att den här koden finns på varje sida på din webbplats. Vi rekommenderar att den klistras in precis innan den avslutande </head>-taggen.
```
<!-- Matomo -->
<script>
  var _paq = window._paq = window._paq || [];
  /* tracker methods like "setCustomDimension" should be called before "trackPageView" */
  _paq.push(['trackPageView']);
  _paq.push(['enableLinkTracking']);
  (function() {
    var u="//172.19.0.2/";
    _paq.push(['setTrackerUrl', u+'matomo.php']);
    _paq.push(['setSiteId', '1']);
    var d=document, g=d.createElement('script'), s=d.getElementsByTagName('script')[0];
    g.async=true; g.src=u+'matomo.js'; s.parentNode.insertBefore(g,s);
  })();
</script>
<!-- End Matomo Code -->
```

Om du vill göra mer än att spåra antal sedda sidor, titta på Matomos lista av dokumentation för Javascripts Spårning, där hittar du en lista med tillgängliga funktioner. Använd dessa funktioner för att spåra mål, skräddarsy variabler, e-handel, övergivna korgar med mera.

Observera: Efter installationen, kommer du kunna skräddarsy din spårningskod i Spårnings Kod admin delen.
Loggfilsanalys

Om Javascript-spårning inte är möjlig kan du använda loggfilsanalys som en alternativ metod för att spåra webbplatsens användare.
Mobilappar och SDKs

Är det inte en webbplats du vill analysera? Du kan även spåra mobilappar eller någon annan typ av applikation med en av de tillgängliga SDK: erna.
HTTP Spårnings-API

Med HTTP Tracking API kan du spåra det mesta. Det här kan vara användbart om du använder ett programmeringsspråk för vilket ingen SDK finns än. Det kan också vara användbart när du vill spåra enheter eller applikationer på ett speciellt sätt.

Hjälp för stora Matomo-instanser

För medium och högtraffikerade webbsidor finns det specifika optimeringar som bör göras för att hjälpa Matomo att bli snabbare (exempel på sådana är inställningar och automatisk-akrivering).

Läs det här för att lära dig mer. 