## Potentielle App Idee

Eine App, die eine public Api anbindet wie z.B. (Filme, Pokemons etc...). Die App sollte eine Page mit einer Liste der Elemente haben und eine Detailseite.
Auf der Listen Page kann man per Textsuche filtern.
Dadurch werden folgende technische Aspekte berücksichtigt:

* Projektsetup über vite:
  * besseres Vergleichbarkeit der Apps als wenn die vue cli bzw create-react-app benutzt wird
  * vite is the future. Extrem schneller Dev Server, effizientes Bundling und viele andere
    [Features](https://vitejs.dev/guide/features.html)
* Routing mit und ohne Params, vue router und react router v6
* Laden von Daten über eine Api mittels fetch oder axios, erstellen eines react hooks bzw vue composables mit den states und methods.
* Reactivity system in react und vue (watch, watchEffect, ref, computed etc bzw useMemo, useEffect, useState ...)
* React functional components mit JSX vs Vue SFC mit <script setup>
* Scoped css in Vue default in components und in React durch den import von css modules
* windi-css einbinden mittels vite plugin
* iconify icons mittels vite plugin und auto import

### frei zugängliche Apis
[public apis](https://github.com/public-apis/public-apis)