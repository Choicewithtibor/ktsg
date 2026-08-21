# Családi Főkönyv — beüzemelés

Ez a csomag egy telepíthető webapp (PWA). Az `index.html` **kétféle
módban** működik, ugyanabból a fájlból:

- **Helyi mód** (alapállapot, amíg a `firebaseConfig` placeholder
  marad): nincs bejelentkezés, az adatok a Claude-beszélgetésben vagy
  a böngésződben tárolódnak. Ez a mód azonnal tesztelhető, semmilyen
  beállítás nem kell hozzá.
- **Felhős mód**: ha kitöltöd a saját Firebase-projekted adataival,
  az app automatikusan bejelentkezős, eszközök közötti szinkronra
  vált. Az alábbi lépések ehhez kellenek, egyszer végigcsinálva.

## 1. Firebase-projekt létrehozása

1. Nyisd meg: https://console.firebase.google.com
2. "Add project" → adj neki egy nevet (pl. `csaladi-fokonyv`) → Google
   Analytics kikapcsolható, nem kell hozzá.

## 2. Bejelentkezés (Authentication) bekapcsolása

1. A bal oldali menüben: **Build → Authentication → Get started**
2. **Sign-in method** fülön kapcsold be az **Email/Password** szolgáltatót.

## 3. Adatbázis (Firestore) létrehozása

1. **Build → Firestore Database → Create database**
2. Válaszd a **Production mode**-ot, régiónak pl. `europe-west3`
   (Frankfurt) vagy bármi közeli.
3. Létrejötte után a **Rules** fülön cseréld le a szabályokat erre,
   majd **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/ledger/{docId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Ez garantálja, hogy mindenki csak a saját adatait éri el.

## 4. Web app regisztrálása és a config kimásolása

1. A projekt főoldalán kattints a **`</>`** (web) ikonra.
2. Adj neki egy becenevet, "Firebase Hosting" pipát NEM kell bejelölni.
3. Megkapod a `firebaseConfig` objektumot — másold ki.
4. Nyisd meg az `index.html`-t, keresd meg ezt a részt (közel az elejéhez):

```js
const firebaseConfig = {
  apiKey: "IDE_JÖN",
  authDomain: "IDE_JÖN.firebaseapp.com",
  projectId: "IDE_JÖN",
  storageBucket: "IDE_JÖN.appspot.com",
  messagingSenderId: "IDE_JÖN",
  appId: "IDE_JÖN"
};
```

5. Cseréld le a mezőket a Firebase Console-ból kimásolt értékekre.

## 5. Feltöltés — a repó maradhat privát

GitHub ingyenes csomagjánál a Pages funkció **csak publikus repóból**
publikál — ha ezt nem szeretnéd, a legegyszerűbb megoldás a Netlify,
ahol a repó privát maradhat:

1. Hozz létre egy **privát** GitHub repót (pl. `csaladi-fokonyv`),
   töltsd fel bele mind az 5 fájlt (`index.html`, `manifest.json`,
   `sw.js`, `icon-192.png`, `icon-512.png`) — a GitHub webes "Add
   file → Upload files" felületén is, parancssor nélkül.
2. Nyisd meg: https://app.netlify.com és lépj be (akár a GitHub
   fiókoddal is) — ingyenes.
3. **Add new site → Import an existing project → GitHub** → engedélyezd
   a hozzáférést, majd válaszd ki a repót.
4. Build parancs: hagyd üresen. Publish directory: `/` (gyökér) →
   **Deploy site**.
5. Pár másodperc múlva megkapod az élő linket (pl.
   `csaladi-fokonyv-xyz.netlify.app`) — a GitHub repó közben végig
   privát marad, csak a kész oldal publikus.

Ha egyáltalán nem akarsz GitHub-ot használni: az **app.netlify.com/drop**
oldalra egyszerűen rá is húzhatod a mappát repó nélkül — ekkor viszont
minden módosításnál kézzel kell újra felhúznod.

*(Ha mégis a GitHub Pages mellett maradnál: az ingyenes csomagon csak
publikus repóból működik, privát repóhoz GitHub Pro kell — havi kb.
4 dollár.)*

## 6. Az engedélyezett domain hozzáadása Firebase-hez

1. Vissza a Firebase Console-ba: **Authentication → Settings →
   Authorized domains → Add domain**
2. Add hozzá a kapott domaint (pl. `csaladi-fokonyv-xyz.netlify.app`),
   különben a bejelentkezés nem fog működni éles környezetben.

## 7. Kész

Nyisd meg a linket, hozz létre egy fiókot (email + jelszó — ezt
osszátok meg egymással a családban, ha közösen szeretnétek
használni), és onnantól minden eszközön ugyanazt az adatot látjátok.
Mobilon a böngésző felajánlja a "Kezdőképernyőhöz adás" opciót is.
