VARGTIMMEN.NU  -  Direction B "Constellation"
=============================================

Innehåll
  index.html   Hela sidan (innehåll, layout och logik)
  support.js   Sidans motor (ska ligga bredvid index.html, ändra inte)
  assets/      Bilder, loggor, vargar och förhandsvideor

Gå live
  1. Ladda upp HELA mappens innehåll (index.html, support.js och assets/)
     till webbhotellet, så att index.html ligger i roten för vargtimmen.nu.
     Det fungerar på alla vanliga statiska hostar (Netlify, Cloudflare Pages,
     Vercel, GitHub Pages, one.com m.fl.). Ingen databas eller server behövs.
  2. Sidan måste ligga på en riktig https-adress. Om du dubbelklickar på
     index.html direkt från datorn laddas inte vargarna och loggan (webbläsaren
     blockerar det) och YouTube-filmerna spelas inte.
  3. YouTube: varje film måste ha "Allow embedding" påslaget i YouTube Studio.
     Filmerna är inbäddade via youtube-nocookie.com.

Ändra innehåll
  Projekten (titel, kund, år, YouTube-ID, credits) finns i listan "data" i
  index.html. Hitta den genom att söka på "Lootbox". Förhandsvideorna ligger i
  assets/ och pekas ut med prev: 'assets/...'.

Obs
  Webbläsarens konsol kan visa några 404/"Expected length"-varningar vid
  start. De kommer från mallen innan sidan har ritats och påverkar inget.
  Typsnittet (Hanken Grotesk) hämtas från Google Fonts.
