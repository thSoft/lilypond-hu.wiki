# 1. lépés #

Válassz ki egy szimpatikus lefordítandó részt [ilyen prioritási sorrendben](http://lilypond.org/doc/development/Documentation/contributor/documentation-translation-details#files-to-be-translated), [nézd meg](https://github.com/thSoft/lilypond-hu/issues), hogy foglalkozik-e már valaki vele, és ha még szabad, [jelezd](https://github.com/thSoft/lilypond-hu/issues/new), hogy lefoglaltad.

Tipp: Ha a program üzeneteit (`po/hu.po`) fordítod, próbáld meg kicsalni az üzeneteket a programból, hogy tisztában legyél a kontextusukkal.

# 2. lépés #

Minél magasabb szintű közreműködő vagy, annál jobban elősegíted, hogy mihamarabb életbe lépjen a fordításod.

## 1. szint ##

Követelmények:
  * [Google Dokumentumok](https://docs.google.com)

Hozz létre egy [Google Dokumentumot](https://docs.google.com), és oszd meg a [levelezőlistán](mailto:lilypond-hu@googlegroups.com). Apró javításokról egyszerűen küldj e-mailt.

## 2. szint ##

Követelmények:
  * [GitHub fiók](https://github.com)
  * [Texinfo ismeret](http://lilypond.org/doc/development/Documentation/contributor/texinfo-introduction-and-usage-policy)

A fájlok szerkesztése egyszerűen a böngészőben történik:
  * [itt](https://github.com/thSoft/lilypond-hu/tree/translation/Documentation/hu) válaszd ki a fordítandó fájlt (érdemes elmenteni könyvjelzőbe)
  * kattints az **Edit this file** gombra
  * végezd el a szerkesztést
  * írd le a módosításodat röviden
  * kattints a **Commit changes** gombra
  * küldd el a létrejövő pull requestet

## 3. szint ##

Követelmények:
  * [VirtualBox](https://www.virtualbox.org/)
  * Linux parancssor ismeret
  * [Git ismeret](http://git-scm.com)

Mielőtt elküldenéd a pull requestet, ellenőrizd a fordítást a saját gépeden! A pull requestbe írd bele, hogy ezt már megtetted!

  * Telepítsd a [LilyDev](http://lilypond.org/doc/development/Documentation/contributor/lilydev) virtuális gépet.
  * Klónozd a honosítási repository-t:
```
git clone https://github.com/<GitHub felhasználóneved>/lilypond-hu
```
  * [Fordítsd le](http://lilypond.org/doc/development/Documentation/contributor/compiling-with-lilydev) a LilyPondot és a dokumentációt.

Ezután mindig, amikor változtatsz valamit a magyar fordításon, elegendő ezeket a parancsokat kiadnod:

```
cd lilypond-hu/build/Documentation/hu
make doc
cd ../..
make out=www WWW-post
cd ../..
```

# 3. lépés #

Amikor kész van egy fordítási csomag, Harmath Dénes a változásokat pusholja a központi repositoryba. Amikor kijön egy új fejlesztési verzió (kb. 1-2 havonta), a fordítás megtekinthető [itt](http://lilypond.org/doc/development/Documentation/web/index.hu.html).
