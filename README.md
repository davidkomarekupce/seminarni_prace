# Deskly

Frontend webové aplikace pro rezervaci kanceláří v coworkingu firmy Kulatý stůl s.r.o. Semestrální práce, autor David Komárek.

Web je statický, napsaný jen v HTML a CSS, bez frameworků a bez JavaScriptu. Spustí se otevřením souboru `index.html`.

## Stránky

`index.html` je úvodní stránka s vyhledáváním, typy místností a členstvím, `kancelare.html` přehled místností s filtrem, `rezervace.html` formulář požadavku se souhrnem, `moje-rezervace.html` účet uživatele s čekací listinou, `administrace.html` přehledy a správa dat a `ucet.html` přihlášení s registrací.

## Responzivita

Styly jsou psané od mobilu nahoru se třemi breakpointy: 40rem (640 px), 62rem (992 px) a 75rem (1200 px).

## Technické poznámky

Rozložení používá CSS Grid a Flexbox, barvy jsou v proměnných. Mobilní menu funguje bez JavaScriptu přes atribut `popover`, pole pro pravidelnou rezervaci se zobrazuje selektorem `:has()` a registrace i zrušení rezervace se rozbalují elementem `details`. Písmo Manrope (licence SIL OFL) je ve složce `fonts`. Fotografie pocházejí z Unsplash (Unsplash License) a načítají se z jeho serveru, takže k jejich zobrazení je potřeba internet.

Údaje na stránkách (ceny, jména, obsazenost) jsou ukázkové.
